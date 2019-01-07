### Overview

You can connect to your Basix PBX using WebSockets and get notified of events as they happen in it. 

For efficiency, event data is encoded in BERT format (http://bert-rpc.org/) so we provide this message_parser to decode this data into a javascript object.

You get notification of changes in elements your PBX. This includes channels being created/destroyed, being put into and put out of ring queues, being parked/unparked and notification of core database element changes (users, groups, group_members and terminals).

### Elements
  - channel: an ordinary channel. If you connect using you API token you will be notified of events in all channels in the PBX. If you connect using session authentication (meaning a user is identified), you will be notified only about channels that belong to calls related to that user (channel.user_id = YOUR_USER_ID) unless you specify ws_cti?full_events=true in the connection URL (but only allowed for pbx admins).
  - queued_channel: a channel that was put into a ring queue.
  - parked_channel: a channel that was parked on a parking slot.
  - user: a user in the pbx
  - group: a group in the pbx
  - group_member: a group membership relation in the pbx
  - terminal: a terminal in the pbx

### Events
  - initial_info: notifies current state of all elements of the same category present in the PBX. It is an array of element objects. This is sent once immediately after the WS connection is established for each element category mentioned above.
  - info_event: notifies when an element is added/updated/removed.

### Usage

The message_parser object should be initialized with callback functions that will handle each event like this:

```
var MessageParser = require('basix_cti').message_parser;

MessageParser.init({
        on_initial_info: function(element_name, data) {
                console.log("on_initial_info for " + element_name);
                console.dir(data);
        },
        on_info_event: function(element_name, data) {
                console.log("on_info_event for " + element_name);
                console.dir(data);
        },
});
```

Then, when a WS message is received, it should be passed to the method handle_message and it will call the callback functions as needed:
```
ws_client.on('message', function(message) {
        MessageParser.handle_message(message);
});
```

We don't enforce a WebSocket implementation: you can chose whichever one you prefer or is available in your javascript environment and then pass whatever message you receive to method handle_message.
So, you take care of connecting to the PBX server and handling disconnection/reconnection etc and just pass whatever data is received to our message_parser. 

### chan_info field specification

  * **uuid**: Channel UUID (unique identifier)
  * **direction**: 'inbound' (call received by PBX) or 'outbound' (call initiated by PBX)
  * **peer_location**: 'internal' (peer from INSIDE the PBX, like in station to station calls) or 'external' (peer is at PSTN)
  * **calling_name**: name of caller (if available: usually, in station to station calls) 
  * **calling_number**: number of caller
  * **called_number**: number of callee
  * **offer_timestamp**: timestamp from epoch in microseconds when the channel was created
  * **answer_timestamp**: timestamp from epoch in microseconds when the channel was answered
  * **hangup_timestamp**: timestamp from epoch in microseconds when the channel was hangup
  * **other_uuid**: in case this channel is connected/bridged to another channel, this field will contain the UUID of the other channel
  * **user_name**: in case the peer in this channel is a user, this field will contain its user name
  * **user_id**: in case the peer in this channel is a user, this field will contain its user id
  * **state**: undefined or state_info object (see below)
  * **group_id**: in case this channel was generated as part of a group call, this field will contain the group id
  * **group_name**: in case this channel was generated as part of a group call, this field will contain the group name
  * **target**: undefined or target_info object (see below)
  * **last_event**: last event that happened in this channel causing this event: NEW_CHANNEL (incoming channel created), CHANNEL_ORIGINATE (outgoing channel created), CHANNEL_ANSWER, CHANNEL_HANGUP, CHANNEL_BRIDGE, CHANNEL_PARK (channel was parked in the PBX. This is not Park/Unpark in park slots), CHANNEL_APPLICATION (channel state has changed)

### state_info specification

  The chan_info.state field will inform the current state the channel is in. Based on it, it will be possible to know if a channel is ringing a user/group, or being processed by IVR, or accessing voicemail etc.
  Base data in the field is:
  * **name** (state name) 
  * **ts** (timestamp when the channel entered the state)

### states and specific data

  * **calling**
    - target_type: 'user' or 'group'
    - target_id: user/group id
    - target_name: user/group name

  * **bridged** (no extra data (see field other_uuid))

  * **voicemail**
    - target_type: 'user' or 'group'
    - target_id: user/group id
    - target_name: user/group name
  
  * **checking_voicemail**
    - target_name: user or group name

  * **calling_siptermination**
    - url: URL being called

  * **calling_external**
    - address: PSTN number

  * **ivr**
    - ivr_id

  * **system_operation**
    - operation

  * **conference**
    - room_id

  * **plivo** (no extra data)

  * **park**
    - park_slot


### target_info specification
  The chan_info.target field contains data about the internal target of the channel (a target is a user or a group in the PBX):

  * **type**: 'user' or 'group'
  * **id**: user/group id
  * **name**: user/group name
  * **address**: address used to reach the user/group (usually the PSTN DID used to call the target).

