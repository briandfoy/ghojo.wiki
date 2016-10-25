## Asking questions with discrete answers

For example, "Am I logged in?"

* returning 0 means that the answer is no
* returning 1 means that the answer is yes
* returning undef means that the answer is unknown

## Performing an operation

For example, "Create this repository"

* return a Ghojo::Result object and check is_success or is_error

## Processing results with a callback

* returning a defined value means keep going
* returning an undefined value signals to stop fetching or processing results (returning what's collected so far)