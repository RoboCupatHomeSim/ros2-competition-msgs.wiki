# ROS 2 Messages for Human Navigation

## Control HSR

For ROS 2 messages used to control the robot, please refer to the page below.  
[[RosMessage-HSR]]

## 1. Messages from/to the moderator
Basic competition messages are sent and received using the topics below.

|No | Topic Name                         | Direction  | Message Type             | Description |
|:-:| ---------------------------------- |:----------:| ------------------------ | ------------|
| 1 | /human_navigation/<br>message/to_robot     | SIGVerse ⇒ | HumanNaviMsg | Event message from<br> Robot to Avatar |
| 2 | /human_navigation/<br>message/to_moderator | ROS ⇒      | HumanNaviMsg | Event message from<br> Avatar to Robot |

**Note:** SIGVerse ⇒: SIGVerse to User's ROS Node, ROS ⇒: User's ROS Node to SIGVerse

```
[human_navigation_msgs/msg/HumanNaviMsg]
string message
string detail
```

For details of event messages please see the following table.

|No | Event                | Direction   | message         | detail|
|:-:| ------------------- |:------:| --------------- | -------|
| 1 | Send Are_you_ready? | Moderator ⇒ | Are_you_ready? | (blank) |
| 2 | Send I_am_ready | Robot ⇒ | I_am_ready | (blank) |
| 3 | Request of guidance message | Moderator ⇒ | Guidance_request | (blank) |
| 4 | End of session | Moderator ⇒ | Task_finished | (blank) |
| 5 | Go to next session | Moderator ⇒ | Go_to_next_session | (blank) |
| 6 | Send Give_up | Robot ⇒ | Give_up | (blank) |
| 7 | Give up | Moderator ⇒ | Task_failed  | Give_up |
| 8 | Time is up | Moderator ⇒ | Task_failed | Time_is_up |
| 9 | Succeeded the task | Moderator ⇒ | Task_succeeded | (blank) |
| 10 | All tasks finished | Moderator ⇒ | Mission_complete | (blank) |
| 11 | Request of avatar status | Robot ⇒ | Get_avatar_status| (blank) |
| 12 | Request of object status | Robot ⇒ | Get_object_status| (blank) |
| 13 | Request of speech state | Robot ⇒ | Get_speech_state| (blank) |
| 14 | TTS is running | Moderator ⇒ | Speech_state | Is_speaking |
| 15 | TTS is not running | Moderator ⇒ | Speech_state | Is_not_speaking |
| 16 | TTS started an utterance | Moderator ⇒ | Speech_result | Started |
| 17 | TTS finished an utterance | Moderator ⇒ | Speech_result | Finished |

**Note:** Moderator ⇒: Moderator to Robot, Robot ⇒: Robot to Moderator


## 2. Task Information

The task information is sent from the moderator. The environment, objects to manipulate, and the destination to place the target object are included in the task information.

|No | Topic Name                         | Direction  | Message Type             | Description |
|:-:| ---------------------------------- |:----------:| ------------------------ | ------------|
| 1 | /human_navigation/<br>message/task_info     | SIGVerse ⇒ | HumanNaviTaskInfo | Information needed to perform the task  |

**Note:** SIGVerse ⇒: SIGVerse to User's ROS Node, ROS ⇒: User's ROS Node to SIGVerse


```
[human_navigation_msgs/msg/HumanNaviTaskInfo]
string environment_id
HumanNaviObjectInfo target_object
HumanNaviDestination destination
HumanNaviObjectInfo[] non_target_objects
HumanNaviObjectInfo[] furniture
```
|No | Name       | Description |
|:-:| ---------- | ------------|
| 1 | environment_id | Room layout ID |
| 2 | target_object | Label, position, and orientation of the target object |
| 3 | destination | Anchor position, orientation, and size of designated area to place the target object|
| 4 | non_target_objects | Label, position, and orientation of objects excepting the target object |
| 5 | furniture | Label, position, and orientation of furniture objects |


```
[human_navigation_msgs/msg/HumanNaviObjectInfo]
string name
geometry_msgs/Point position
geometry_msgs/Quaternion orientation
```

|No | Name                               | Description |
|:-:| ---------------------------------- | ------------|
| 1 | name | Label name of the object |
| 2 | position| Position of the object in the ROS coordinate system |
| 3 | orientation| orientation of the object in the ROS coordinate system |


```
[human_navigation_msgs/msg/HumanNaviDestination]
geometry_msgs/Point position
geometry_msgs/Quaternion orientation
geometry_msgs/Point size
```

|No | Name                               | Description |
|:-:| ---------------------------------- | ------------|
| 1 | position| Anchor position of the destination in the ROS coordinate system |
| 2 | orientation| Orientation of the destination in the ROS coordinate system |
| 3 | size | Area size of the destination |

## 3. Guidance Message

The natural language instructions are provided audibly and visually to the test subject by sending the guidance message.
The number of characters used in the instruction should not exceed 400.  
Although the size of characters in message board effect in Unity is automatically adjusted according to the number of characters, please be careful the size of a text area in the message board effect if you send long sentences with a lot of large characters (i.e., capital letters).  
The robot can give instructions at any time.

|No | Topic Name                         | Direction  | Message Type             | Description |
|:-:| ---------------------------------- |:----------:| ------------------------ | ------------|
| 1 | /human_navigation/<br>message/guidance_message     | Robot ⇒ | HumanNaviGuidanceMsg | Instruction statement and display target |

**Note:** SIGVerse ⇒: SIGVerse to User's ROS Node, ROS ⇒: User's ROS Node to SIGVerse

```
[human_navigation_msgs/msg/HumanNaviGuidanceMsg]
string message
string display_type
string source_language
string target_language
```
|No | Name                               | Description |
|:-:| ---------------------------------- | ------------|
| 1 | message | Instruction statement by natural language |
| 2 | display_type | Target message boards to show the instruction statement for the test subject <br> **"All"** : instruction is shown above the robot and in the HMD of the test subject <br> **"RobotOnly"** : instruction is shown only above the robot <br> **"AvatarOnly"** : instruction is shown only in the HMD <br> **"None"** : instructions are provided to the test subject only verbally|
| 3 | source_language | **Blank("")**.  <br> Set the ISO-639-1 language code (e.g. "en") if you want to translate, or the blank if you do not.  <br> PC setup and Internet connection are required for translation. |
| 4 | target_language | **Blank("")**.  <br> Set the ISO-639-1 language code (e.g. "ja") if you want to translate, or the blank if you do not.  <br> PC setup and Internet connection are required for translation.  |

## 4. Avatar Status

The robot can receive the current status of the avatar by sending "Get_avatar_status" message to the moderator.

|No | Topic Name                         | Direction  | Message Type             | Description |
|:-:| ---------------------------------- |:----------:| ------------------------ | ------------|
| 1 | /human_navigation/<br>message/avatar_status     | SIGVerse ⇒ | HumanNaviAvatarStatus | Avatar status |

**Note:** SIGVerse ⇒: SIGVerse to User's ROS Node, ROS ⇒: User's ROS Node to SIGVerse


```
[human_navigation_msgs/msg/HumanNaviAvatarStatus]
geometry_msgs/Pose head
geometry_msgs/Pose body
geometry_msgs/Pose left_hand
geometry_msgs/Pose right_hand
string object_in_left_hand
string object_in_right_hand
bool is_target_object_in_left_hand
bool is_target_object_in_right_hand
```

|No | Name       | Description |
|:-:| ---------- | ------------|
| 1 | head | Position and orientation of Avatar's head |
| 2 | body | Position and orientation of Avatar's chest (EthanSpine2) |
| 3 | left_hand | Position and orientation of Avatar's left hand |
| 4 | right_hand | Position and orientation of Avatar's right hand |
| 5 | object_in_left_hand | Label of the object in the left hand |
| 6 | object_in_right_hand | Label of the object in the right hand |
| 7 | is_target_object_in_left_hand | Whether the object in left hand is the target object |
| 8 | is_target_object_in_right_hand | Whether the object in right hand is the target object |

## 5. Object Status
The robot can receive the current status of the objects by sending "Get_object_status" message to the moderator.

|No | Topic Name                         | Direction  | Message Type             | Description |
|:-:| ---------------------------------- |:----------:| ------------------------ | ------------|
| 1 | /human_navigation/<br>message/object_status     | SIGVerse ⇒ | HumanNaviObjectStatus | Object status |

**Note:** SIGVerse ⇒: SIGVerse to User's ROS Node, ROS ⇒: User's ROS Node to SIGVerse

```
[human_navigation_msgs/msg/HumanNaviObjectStatus]
HumanNaviObjectInfo target_object
HumanNaviObjectInfo[] non_target_objects
```

|No | Name       | Description |
|:-:| ---------- | ------------|
| 1 | target_object | Label, position, and orientation of the target object |
| 2 | non_target_objects | Label, position, and orientation of objects excepting the target object |
