# Cancellable background work

An index rebuild can take longer than an LSP callback should wait. Run each
rebuild in a supervised task, and let a separate GenServer own the tasks and
report their progress. In GenLSP, `handle_info/2` runs in a worker process, so
it is not the place to own a task and receive that task's result.

This example uses server-initiated work-done progress. Only call `start_job/4`
after the client advertises `capabilities.window.workDoneProgress` in
`initialize`. Call it from a worker or an asynchronous callback: it waits for
the client to acknowledge `window/workDoneProgress/create`, but does not wait
for the job. Run work without these progress notifications for clients that do
not support them; do not start tracked work if the client rejects the create
request.

The create request ID matches a JSON-RPC response. The progress token is
sent to the editor with each `$/progress` notification and comes back in
`window/workDoneProgress/cancel`. The task's monitor reference stays inside
the BEAM and matches its result or `:DOWN` message.

```elixir
defmodule MyServer.ProgressJobs do
  use GenServer

  alias GenLSP.Notifications.DollarProgress
  alias GenLSP.Requests.WindowWorkDoneProgressCreate
  alias GenLSP.Structures.{ProgressParams, WorkDoneProgressCreateParams}

  def start_link(opts) do
    GenServer.start_link(__MODULE__, Keyword.fetch!(opts, :task_supervisor),
      name: Keyword.fetch!(opts, :name)
    )
  end

  def start_job(jobs, lsp, title, work) do
    token = "index-#{System.unique_integer([:positive])}"

    request = %WindowWorkDoneProgressCreate{
      id: "create-" <> token,
      params: %WorkDoneProgressCreateParams{token: token}
    }

    case GenLSP.request(lsp, request, 5_000) do
      nil -> GenServer.cast(jobs, {:start, lsp, token, title, work})
      %GenLSP.ErrorResponse{} = error -> {:error, error}
    end
  end

  def cancel(jobs, token), do: GenServer.cast(jobs, {:cancel, token})

  @impl true
  def init(supervisor), do: {:ok, %{supervisor: supervisor, jobs: %{}}}

  @impl true
  def handle_cast({:start, lsp, token, title, work}, state) do
    owner = self()

    task =
      Task.Supervisor.async_nolink(state.supervisor, fn ->
        work.(fn message -> send(owner, {:progress, token, message}) end)
      end)

    progress(lsp, token, %{"kind" => "begin", "title" => title, "cancellable" => true})
    {:noreply, put_in(state.jobs[token], {task, lsp})}
  end

  def handle_cast({:cancel, token}, state) do
    case Map.pop(state.jobs, token) do
      {nil, _jobs} ->
        {:noreply, state}

      {{task, lsp}, jobs} ->
        Task.shutdown(task, :brutal_kill)
        finish(lsp, token, "Cancelled")
        {:noreply, %{state | jobs: jobs}}
    end
  end

  @impl true
  def handle_info({:progress, token, message}, state) do
    case state.jobs[token] do
      {_task, lsp} ->
        progress(lsp, token, %{"kind" => "report", "message" => message, "cancellable" => true})

      nil ->
        :ok
    end

    {:noreply, state}
  end

  def handle_info({ref, result}, state) when is_reference(ref) do
    Process.demonitor(ref, [:flush])
    finish_task(state, ref, if(match?({:error, _}, result), do: "Failed", else: "Finished"))
  end

  def handle_info({:DOWN, ref, :process, _pid, _reason}, state) do
    finish_task(state, ref, "Failed")
  end

  defp finish_task(state, ref, message) do
    case Enum.find(state.jobs, fn {_token, {task, _lsp}} -> task.ref == ref end) do
      {token, {_task, lsp}} ->
        finish(lsp, token, message)
        {:noreply, %{state | jobs: Map.delete(state.jobs, token)}}

      nil ->
        {:noreply, state}
    end
  end

  defp finish(lsp, token, message) do
    progress(lsp, token, %{"kind" => "end", "message" => message})
  end

  defp progress(lsp, token, value) do
    GenLSP.notify(lsp, %DollarProgress{params: %ProgressParams{token: token, value: value}})
  end
end
```

Put these children under the same supervisor (for example, with
`:one_for_all` so they restart together):

```elixir
[
  {Task.Supervisor, name: MyServer.IndexTasks},
  {MyServer.ProgressJobs, name: MyServer.ProgressJobs, task_supervisor: MyServer.IndexTasks}
]
```

Pass an arity-one function to
`MyServer.ProgressJobs.start_job(MyServer.ProgressJobs, lsp, "Index project", work)`.
It receives a function for reporting messages, and can return `{:error, reason}`
to signal failure without raising. Choose how to handle a create request
timeout in the caller; the example starts no task in that case.

Add this clause before the catch-all notification handler in your GenLSP module:

```elixir
@impl true
def handle_notification(
      %GenLSP.Notifications.WindowWorkDoneProgressCancel{params: %{token: token}},
      lsp
    ) do
  MyServer.ProgressJobs.cancel(MyServer.ProgressJobs, token)
  {:noreply, lsp}
end
```

The owner sends one `end` notification for whichever event it processes first:
completion, failure, or cancellation. It then forgets that job, so repeated or
late cancellation and late reports do not affect other tasks. Use abrupt
shutdown only for work safe to interrupt; give jobs that need to clean up a
way to stop cooperatively. This is not `$/cancelRequest`, which cancels an LSP
request by its JSON-RPC ID, not a background job by its progress token.

See [Credo Language Server #14](https://github.com/elixir-tools/credo-language-server/pull/14)
for the use case that motivated this pattern.
