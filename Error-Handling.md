## mysql.Error


## List of errors
|Code |Constant              | Message                                            |
|-----|----------------------|----------------------------------------------------|
|0    |ErrWarning            |Execution of last statement resulted in warning(s)  |
|9000 |ErrUnknown            |Unknown error                                       |
|9001 |ErrConnection         |Can't connect to the server (%s)                    |
|9002 |ErrRead               |Can't read data from connection (%s)                |
|9003 |ErrWrite              |Can't write data to connection (%s)                 |
|9004 |ErrSSLSupport         |Server does not support SSL connection              |
|9005 |ErrSSLConnection      |Can't establish SSL connection with the server (%s) |
|9006 |ErrCompressionSupport |Server does not support packet compression          |
|9007 |ErrCompression        |Compression error (%s)                              |
|9008 |ErrInvalidType        |Invalid type (%s)                                   |
|9009 |ErrInvalidDSN         |Can't parse data source name (%s)                   |
|9010 |ErrInvalidProperty    |Invalid value for property '%s' (%s)                |
|9011 |ErrScheme             |Unsupported scheme '%s'                             |
|9012 |ErrCursor             |Cursor is closed                                    |
|9013 |ErrFile               |File operation failed (%s)                          |
|9014 |ErrInvalidPacket      |Invalid/unexpected packet received                  |