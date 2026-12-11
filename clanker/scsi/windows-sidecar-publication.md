# Windows raw overlay replacement with open handles

A Windows write to a raw disk overlay originally failed when IRIS tried to
sync the containing directory. Upstream skips that directory sync on Windows.
The fork also tried a direct `MoveFileExW` write-through rename and closed
the background sync worker’s handle before each replacement. A second node
can still hold its own append handle, and replacement then failed in the
Windows recovery and snapshot tests.

Follow upstream’s `save_dirty_sidecar` and `Background::sync_pending`. Rust’s
`std::fs::rename` can replace the record while another IRIS append handle is
open. The read-only raw disk flush fix landed separately in
[upstream PR #903](https://github.com/techomancer/iris/pull/903).
See [Windows directory sync](windows-cannot-fsync-a-directory.md).

Run `the_dirty_sidecar_can_be_replaced_repeatedly` on native Windows. It
keeps the previous append handle open across replacement, then appends to
the new record and checks which sectors survive reopening.
