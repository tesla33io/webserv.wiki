## 📋 Tasks List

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
| Error pages from config                                                                        | ❕ TODO |
| Serve a fully static website                                                                   | ✅ Done |
| File upload                                                                                    | 🚧 WIP  |
| Request timeout (prevent hanging indefinitely)                                                 | ✅ Done |
| Web-browser tests (Chrome, Firefox, Safari)                                                    | ❕ TODO |
| Request headers handling (like **nginx**)                                                      | ❕ TODO |
| Default config file path                                                                       | ✅ Done |
| Multiple servers per config                                                                    | ✅ Done |
| `GET` requests                                                                                 | ✅ Done |
| `POST` requests                                                                                | ❕ TODO |
| `DELETE` requests                                                                              | ❕ TODO |
| **Chunked** requests                                                                           | ✅ Done |
| **Chunked** responses                                                                          | 🚧 WIP  |
| `Connection: keep-alive`                                                                       | 🚧 WIP  |
| Config file parsing                                                                            | ✅ Done |
| Execution of CGI                                                                               | ✅ Done |
| **env** setup for CGI                                                                          | ✅ Done |
| CGI-request handling                                                                           | ✅ Done |
| CGI-response generation                                                                        | ✅ Done |
| CGI-response chunking                                                                          | ❕ TODO |
| CGI file access                                                                                | ❕ TODO |
| Make default testing/eval configs                                                              | ❕ TODO |
| [`Siege`](https://github.com/JoeDog/siege)/[`locust`](https://locust.io/) testing/benchmarking | ❕ TODO |
| Redirection                                                                                    | ❕ TODO |
| Directory listing                                                                              | ❕ TODO |
| Max body size check                                                                            | ❕ TODO |
---

### 💡 Ideas

| Idea                           | Status |
| ------------------------------ | ------ |
| Handle CGI-I/O through `epoll` | ❕ TODO |
