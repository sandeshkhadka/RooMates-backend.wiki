Socket events:

Server initiated events:
| Events  | Message |
| ------------- | ------------- |
| recentMessages  | <Array of MESSAGE> |
| serverToClientMessage  | MESSAGE  |
| messageDeleted | messageId |

type MESSAGE = 
{
        id: string;
        message: string;
        sender: string;
        timestamp: Date
}


Client initiated events:
| Events  | Message |
| ------------- | ------------- |
| deleteMessage  |  MessageDeleteRequest |
| clientToServerMessage  | ChatMessagePayload  |

type ChatMessagePayload = {
    message: string;
    sender: string;
}

type MessageDeleteRequest = { 
    messageId: string;
    initiater: string;
}
