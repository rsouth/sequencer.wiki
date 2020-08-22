# Grammar

Describes the currently supported grammar. In future this will need to show from which version a token is available.

## Header / Metadata

`:title My Title` adds a title

`:author Author Name` adds an author name

`:date` adds the current date

`:fontsize 16` sets the rendering font size to 16

## Messages

`Client -> Server`
Indicates flow from Client to Server

<img src="https://i.ibb.co/qn00j06/image.png" alt="image" border="0" />

`Server -> Client`
Indicates flow back from Server to Client

<img src="https://i.ibb.co/sgCq1jp/image.png" alt="image" border="0" />

`Client -> Server: Request`
Notes that the type of message being sent from `Client` to `Server` is a `Request`

<img src="https://i.ibb.co/nnkPxW5/image.png" alt="image" border="0" />

`Server --> Client: Response`
Uses a dashed line to represent a reply from `Server` to `Client`.

<img src="https://i.ibb.co/Xk1mq13/image.png" alt="image" border="0">

`Server -> Server: Thinking...`
Self-referential interaction with `Server`

<img src="https://i.ibb.co/jRB2j1J/image.png" alt="image" border="0" />

`Service -> Server` synchronous interaction
`Service ->> Server` synchronous interaction

<img src="https://i.ibb.co/qmNcg9c/image.png" alt="image" border="0">
