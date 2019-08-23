## The Mojo framework

| Module | Contains | Availability |
| --- | --- | --- |
| [mojo.app](Module-mojo.app) | The base [App](Class-mojo.app.App) class and functions for controlling app behavior | Android, iOS, Win8, Glfw, Html5, Flash, Xna, Psm |
| [mojo.graphics](Module-mojo.graphics) | 2D rendering functions and the [Image](Class-mojo.graphics.Image) class | Android, iOS, Win8, Glfw, Html5, Flash, Xna, Psm |
| [mojo.audio](Module-mojo.audio) | Sound and music playback functions | Android, iOS, Win8, Glfw, Html5, Flash, Xna, Psm |
| [mojo.input](Module-mojo.input) | User input functions | Android, iOS, Win8, Glfw, Html5, Flash, Xna, Psm |
| [mojo.asyncloaders](Module-mojo.asyncloaders) | Functions for loading images and sounds asynchronously | Android, iOS, Win8, Glfw, Html5, Flash, Xna, Psm |

## Data I/O and filesystem

| Module | Contains | Availability |
| --- | --- | --- |
| [brl.filestream](Module-brl.filestream) | The [FileStream](Class-brl.filestream.FileStream) class for reading and writing files | Android, iOS, Win8, Glfw, Stdcpp |
| [brl.filesystem](Module-brl.filesystem) | Functions for examining and modifying the filesystem | Android, iOS, Win8, Glfw, Stdcpp |
| [brl.databuffer](Module-brl.databuffer) | The [DataBuffer](Class-brl.databuffer.DataBuffer) class for managing binary data | All |
| [brl.datastream](Module-brl.datastream) | The [DataStream](Class-brl.datastream.DataStream) class for reading and writing databuffers | All |
| [brl.process](Module-brl.process) | The [Process](Class-brl.process.Process) class for executing processes | Glfw, Stdcpp |
| [brl.requesters](Module-brl.requesters) | Simple GUI requesters | Glfw (Windows and MacOS only) |

## Networking

| Module | Contains | Availability |
| --- | --- | --- |
| [brl.url](Module-brl.url) | The [Url](Class-brl.url.Url) class for manipulating urls | All |
| [brl.socket](Module-brl.socket) | The [Socket](Class-brl.socket.Socket) class for low level socket access | Android, iOS, Win8, Glfw, Stdcpp |
| [brl.httprequest](Module-brl.httprequest) | The [HttpRequest](Class-brl.httprequest.HttpRequest) class for making http requests | Android, iOS, Win8, Glfw, Stdcpp |
| [brl.tcpstream](Module-brl.tcpstream) | The [TcpStream](Class-brl.tcpstream.TcpStream) class for synchronous tcp I/O | Android, iOS, Win8, Glfw, Stdcpp |

## Math and Numeric

| Module | Contains | Availability |
| --- | --- | --- |
| [monkey.math](Module-monkey.math) | Math functions | All |
| [monkey.random](Module-monkey.random) | Functions for generating random numbers | All |

## Text and Strings

| Module | Contains | Availability |
| --- | --- | --- |
| [brl.json](Module-brl.json) | The [JsonObject](Class-brl.json.JsonObject) class for using JSON data | All |
| [brl.markdown](Module-brl.markdown) | The [Markdown](Class-brl.markdown.Markdown) class for generating html from simple markdown | All |
| [brl.filepath](Module-brl.filepath) | Functions for manipulating file paths | All |

## Collections

| Module | Contains | Availability |
| --- | --- | --- |
| [monkey.list](Module-monkey.list) | The [List](Class-monkey.list.List˂T˃) class for managing linked lists | All |
| [monkey.stack](Module-monkey.stack) | The [Stack](Class-monkey.stack.Stack˂T˃) class for managing stacks and dynamic arrays | All |
| [monkey.map](Module-monkey.map) | The [Map](Class-monkey.map.Map˂K,V˃) class for managing associative maps | All |
| [monkey.set](Module-monkey.set) | The [Set](Class-monkey.set.Set˂T˃) class for managing sets | All |
| [monkey.deque](Module-monkey.deque) | The [Deque](Class-monkey.deque.Deque˂T˃) class for managing queues | All |
| [brl.pool](Module-brl.pool) | The [Pool](Class-brl.pool.Pool˂T˃) class for managing preallocated objects | All |

## Language

| Module | Contains | Availability |
| --- | --- | --- |
| [monkey.lang](Module-monkey.lang) | Built in functions and classes including [String](Class-monkey.lang.String), [Array](Class-monkey.lang.Array), [Object](Class-monkey.lang.Object) and [Throwable](Class-monkey.lang.Throwable) | All |
| [reflection](Module-reflection) | Functions and classes for language reflection | All |

## Online sevices

| Module | Contains | Availability |
| --- | --- | --- |
| [brl.admob](Module-brl.admob) | The [Admob](Class-brl.admob.Admob) class for using Google's admob service | Android, iOS |
| [brl.monkeystore](Module-brl.monkeystore) | The [MonkeyStore](Class-brl.monkeystore.MonkeyStore) class for making in-app purchases | Android, iOS |
| [brl.gamecenter](Module-brl.gamecenter) | The [GameCenter](Class-brl.gamecenter.GameCenter) class for using Apple's Game Center service | iOS |

## Misecellaneous

| Module | Contains | Availability |
| --- | --- | --- |
| [opengl.gles11](Module-opengl.gles11) | A wrapper module for the OpenGL ES 1.1 API | Android, iOS, Glfw |
| [opengl.gles20](Module-opengl.gles20) | A wrapper module for the OpenGL ES 2.0 API | Android, iOS, Glfw, Html5 |
