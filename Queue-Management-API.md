!!WIP!!

An important function for a queue is the ability to manage the queue external to producers and consumers. Since lasr is an in-process queue, the process must be responsible for management; no other process can safely access the backing store.

To this end, lasr provides an HTTP handler that enables queue management. Users can optionally expose this handler in an application. Operators can use this API described in this document to administer the queue. The management interface does not provide transactional semantics (eg Ack, Nack); do not use it for normal queue operation.

All IDs will be base64url encoded.

* `HEAD /{queue_name}` Get queue metadata. TODO: describe headers that are set.
* `GET /{queue_name}` Get a newline-separated list of messages in the queue.
* `POST /{queue_name}` Send a new message to the queue. The response will contain the ID.
* `DELETE /{queue_name}` Delete the entire queue.

* `HEAD /{queue_name}/{id}` Get message metadata. TODO: describe headers that are set.
* `GET /{queue_name}/{id}` Get the contents of a message keyed by `id`. Does not remove the message.
* `PUT /{queue_name}/{id}` Set the contents of a message keyed by `id` to the body's contents.
* `DELETE /{queue_name}/{id}` Delete the message keyed by `id`.