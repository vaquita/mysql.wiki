## mysql.Error


## List of errors

|Code  | Constant | Message |
|------|----------|---------|
|0
|9000
|9001
|900
|900
|900



// client error codes
const (
        ErrWarning = 0
        ErrUnknown = 9000 + iota
        ErrConnection
        ErrRead
        ErrWrite
        ErrSSLSupport
        ErrSSLConnection
        ErrCompressionSupport
        ErrCompression
        ErrInvalidType
        ErrInvalidDSN
        ErrInvalidProperty
        ErrScheme
        ErrCursor
        ErrFile
        ErrInvalidPacket
)

var errFormat = map[uint16]string{
        ErrWarning:            "Execution of last statement resulted in warning(s)",
        ErrUnknown:            "Unknown error",
        ErrConnection:         "Can't connect to the server (%s)",
        ErrRead:               "Can't read data from connection (%s)",
        ErrWrite:              "Can't write data to connection (%s)",
        ErrSSLSupport:         "Server does not support SSL connection",
        ErrSSLConnection:      "Can't establish SSL connection with the server (%s)",
        ErrCompressionSupport: "Server does not support packet compression",
        ErrCompression:        "Compression error (%s)",
        ErrInvalidType:        "Invalid type (%s)",
        ErrInvalidDSN:         "Can't parse data source name (%s)",
        ErrInvalidProperty:    "Invalid value for property '%s' (%s)",
        ErrScheme:             "Unsupported scheme '%s'",
        ErrCursor:             "Cursor is closed",
        ErrFile:               "File operation failed (%s)",
        ErrInvalidPacket:      "Invalid/unexpected packet received",
}
