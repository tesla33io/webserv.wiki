## 📋 Tasks List


| Task                                                                                           | Status  |
| ---------------------------------------------------------------------------------------------- | ------- |
| Test wrong chunk size                                                                          | ❕ TODO |
| Close connection after `send` failed                                                           | ❕ TODO |
| IP things (0.0.0.0 and 127.0.0.1)                                                              | ❕ TODO |
| Fix the Content Too Large handling                                                             | ❕ TODO |
| Remove double header checks                                                                    | ❕ TODO |

---

| Task                                                                                           | Status  |
| ---------------------------------------------------------------------------------------------- | ------- |
| Make default testing/eval configs                                                              | 🚧 WIP  |
| Check response status code (>=100) when sending it back to client                              | 🚧 WIP  |
| [`Siege`](https://github.com/JoeDog/siege)/[`locust`](https://locust.io/) testing/benchmarking | 🚧 WIP  |

---

| Task                                                                                           | Status  |
| ---------------------------------------------------------------------------------------------- | ------- |
| Cmd line arguments parsing                                                                     | ✅ Done |
| Remain non-blocking                                                                            | ✅ Done |
| `epoll_wait` before any I/O operation                                                          | ✅ Done |
| No `errno` check after I/O operations                                                          | ✅ Done |
| Client connection                                                                              | ✅ Done |
| Client disconnection                                                                           | ✅ Done |
| Accurate HTTP response status codes                                                            | ✅ Done |
| Default error pages                                                                            | ✅ Done |
| Error pages from config                                                                        | ✅ Done |
| Serve a fully static website                                                                   | ✅ Done |
| File upload                                                                                    | ✅ Done |
| Request timeout (prevent hanging indefinitely)                                                 | ✅ Done |
| Default config file path                                                                       | ✅ Done |
| Multiple servers per config                                                                    | ✅ Done |
| `GET` requests                                                                                 | ✅ Done |
| `POST` requests                                                                                | ✅ Done |
| `DELETE` requests                                                                              | ✅ Done |
| **Chunked** requests                                                                           | ✅ Done |
| `Connection: keep-alive`                                                                       | ✅ Done |
| Config file parsing                                                                            | ✅ Done |
| Execution of CGI                                                                               | ✅ Done |
| **env** setup for CGI                                                                          | ✅ Done |
| CGI-request handling                                                                           | ✅ Done |
| CGI-response generation                                                                        | ✅ Done |
| 502 and 504 Gateway error timeout                                                              | ✅ Done |
| Redirection                                                                                    | ✅ Done |
| Directory listing                                                                              | ✅ Done |
| Max body size check                                                                            | ✅ Done |
| Handle CGI-I/O through `epoll`                                                                 | ✅ Done |
| Handle error codes of CGI-process                                                              | ✅ Done |
| Multiple CGIs (two)                                                                            | ✅ Done |
| Request headers handling (like **nginx**)                                                      | ✅ Done |
| Parse the headers before reading body                                                          | ✅ Done |
| Double check all response codes                                                                | ✅ Done |
| Memory leaks                                                                                   | ✅ Done |
| Logger level implementation                                                                    | ✅ Done |



