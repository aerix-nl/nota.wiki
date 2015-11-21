On a MacBook Pro mid-2012 Core i7, 16GB RAM rendering the `example-invoice`
template with preview data takes about 0.37 seconds. Performance
degradations haven't been noticed for queues up to a 100 jobs. Testing beyond
that is still needed. Scability might be hindered because job queues are
traversed using recursion. This is because of the asynchronous nature
of libraries required for rendering. Some investigation on space and time
complexity is still need.