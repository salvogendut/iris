# DMA readback can copy complete rows but must translate each page

Reading a 24-bit surface back into an Octane guest was much slower than
uploading it. A NetBSD wsdisplay probe draws two overlapping triangles,
reads 896 by 696 pixels into its software framebuffer and flips display
pages. With the GR4 raster JIT enabled, 30 such frames took 1562 ms on the
reference host. Copying tiled ABGR8 words and passing page fragments to
the bus in blocks reduced this to 984 ms in the first test, with matching
display and guest checksums. These are whole-frame timings on one host.

The common ABGR8 DMA path used to decode the same source and convert
components at every pixel. It then queued the bytes even for a whole
line, translated each byte separately and issued a bus write per byte.
For a forward, in-bounds wide source, use each tile's contiguous low
words and keep the formatter in the loop. Validate against `pixel_bytes`
for both RE counts, including odd widths, reverse traversal and tile
boundaries. Transfer shapes with leftover bytes still need the queue.

Split the formatted row at **guest** page edges before looking up host
addresses. Keep physical writes on the bus so the RAM device sees them.
Use byte transactions for unmapped devices, recording and replay, and
when the block interface declines a transfer. The host DMA must preserve
the bytes before and after each fragment, including a short last row.
