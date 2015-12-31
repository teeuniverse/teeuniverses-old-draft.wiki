Broadcast is a functionality available in Teeworlds 0.6 that disappear in Teeworlds 0.7. To use it in ModAPI, you can use the CModAPI_Msg_Broadcast object in the following manner:

    CModAPI_Msg_Broadcast MyBroadcastMsg(pGameServer, MODAPIALT_BROADCAST_CHAT);
    MyBroadcastMsg.Send(ClientID, "My broadcast message");

pGameServer is a pointer to a valid CGameContext, ClientID is the CID of the player that will receive the broadcast and "My broadcast message" is the message to send. The option MODAPIALT_BROADCAST_CHAT specifies that if the client does not support broadcast, a chat message will be send to him instead. This option can be replaced by MODAPIALT_BROADCAST_NONE to just ignore clients that are not compatible with broadcasts, or MODAPIALT_BROADCAST_MOTD to send a "Message of the day".

