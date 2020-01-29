
## Scenario 1

Extend the app to prompt for attendee names before the meeting request is sent.

**Suggested Solution**  
Once a room is selected, the bot can respond with a card with an input field for the user to add the attendee UPNs who should be included in the meeting invite.



## Scenario 2

Extend the app code to support conversational commands for Ex: Book room in Contoso Park or Book room 10123.
  
**Suggested Solution**  
Integrate the bot code with Language Understanding Service (LUIS) to build natural language into the bot.



## Scenario 3
Extend app to track additional information associated with meeting rooms.

**Suggested Solution**  
[Microsoft Place APIs](https://docs.microsoft.com/en-us/graph/api/place-list?view=graph-rest-beta&tabs=http) used in the application provides geo-coordinates, room accessibility information, audio/video device information. These details can be stored by extending Azure Function logic with minimal code changes.
