Rooms are where you interact with the game once you are in it! A room on the client links up with a room on the server!


## Room Events

### onCreate
Called when the Room is created on the server

```typescript
room.onCreate.add(() => console.log('Room created!'))
```

---

### onJoin
Called when successfully joining a room

```typescript
room.onJoin.add(() => console.log('Room joined!'))
```

### onMessage
Called when a new message from the server is sent. Takes in two arguments:

| key      | type | optional |
| ----------- | ----------- | -------- |
| action   | string    | false |
| data | any | true |

**Example**
```typescript
room.onMessage.add((action: string, data?: any) => {
  if (action === "NEW_ALERT") {
    alert(data)
  }
})
```

---

### onLeave
Called when you leave a room, either by being kicked or getting disconnected

```typescript
room.onLeave.add(() => console.log('Left the room!'))
```
---

### onError
Called when there is an error joining or creating the room. Includes an argument containing the error.

```typescript
room.onError.add((e) => console.log('Error with the room!', e))
```


You can clear the listeners from any event by running `event.clear()` -- for example: `client.onLeave.clear()`

## Room Methods

### send
Sends a message back up to the room on the server. Takes two arguments:

| key      | type | required |
| ----------- | ----------- | -------- |
| action   | string    | true |
| data | any | false |


**Example**
```typescript
room.send("NEW_CHAT_MESSAGE", "Hi there!")
```

