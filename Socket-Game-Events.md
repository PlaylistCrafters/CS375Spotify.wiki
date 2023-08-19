# joinRoom
- client sends event to join room
- server receives event and registers the player within the game room
```
const exampleJoinRoomEvent = {
  roomId: "roomidstring",
  player: { playerId: "playeridstring", displayName: "larry"},
}
```

# updateLobby
- server sends event when player joins room
- client receives event and displays updated game lobby player list
```
const exampleUpdateLobbyEvent = {
    players: [
        {
          id: "asdfg2394fa",
          displayName: "Larry",
          points: 0,
          isHost: true,
        },
        {
          id: "bgh4123131",
          displayName: "Barry",
          points: 0,
          isHost: false,
        },
    ]
}
```

# startGame
- client (host) sends event to start the game
- server receives event and generates the questions and starts sending question events
```
no data
```

# nextQuestion
- server sends event to clients in room every ~40 seconds (30 seconds for music snippet, 10 seconds for scoreboard)
- server stops sending this event if there are no more questions and sends a "finishGame" event
```
const exampleNextQuestionEvent =  {
  questionType: "song",
  prompt: "What song is this?",
  songUrl: "http://spotify/linktomp3for1",
  answerChoices: ["song1", "song2", "song3", "song4"],
}
```

# submitAnswer
- client sends event after selecting an answer
- server receives event and checks if the answer is correct and updates game room data accordingly
```
const exampleSubmitAnswerEvent = {
    answer: "song1"
}
```

# sendRoundResults
- server sends event after the round is up
- client receives event and displays updated player data and either a red (if wrong) or green (if right) screen
```
const exampleSendRoundResultsEvent = {
    // already sorted with person with most points at the top
    updatedPlayers: [
        {
          id: "asdfg2394fa",
          displayName: "Larry",
          points: 3,
          isHost: true,
        },
        {
          id: "bgh4123131",
          displayName: "Barry",
          points: 2,
          isHost: false,
        },
    ]
    "roundPlayerRankings": ["asdfg2394fa", "bgh4123131"]
}
```

# finishGame
- server sends "finishGame" event to indicate game has ended
- client receives event and displays end screen
```
no data
```