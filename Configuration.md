To avoid having one horrendous section, the plugin splits configuration in 4 parts : 

1. General config (API keys, hologram speed etc).
2. Model config (parameters of each model type).
3. NPC Config (which NPC talks with which model, etc).
4. Limiters config (How to limit players in their usage of which model).

## General Configuration

`openAI: "Your private API key here"` Your private API key for OpenAI models.

`anthropic: "Your private API key here"` Your private API key for Anthropic models.

`hologram-speed: 0.75` How quick the text generation should be for Hologram Talking NPC ?

`models:` See below

`npcs:` See below 

`usage-limits:` See below

## Model types Configuration

`provider: <openAI | anthropic>` Which LLM provider this model should use ? Default: openAI.

`visibility: <shared|private>` Shared models have one memory shared with all users, and display the messages with all users within their range. Private models keep a separate conversation per user and will only send their answer to the triggering player. Default: private

`persistent: <true | false>` Should the model have a memory ? Default: true

`prefix: <String>` The prefix of the model, for example its name.

`system-prompt: <String>` most important part : how will the model act.

`temperature: [0;2]` What sampling temperature to use, between 0 and 2. Higher values like 0.8 will make the output more random, while lower values like 0.2 will make it more focused and deterministic.

`max-tokens:` Integer The maximum number of tokens that can be generated in the chat completion.

`frequency-penalty: [-2;2]` Number between -2.0 and 2.0. Positive values penalize new tokens based on their existing frequency in the text so far, decreasing the model's likelihood to repeat the same line verbatim.


## NPC (Talking Citizens) 

`citizen-id: ` The ID of the Citizens in which the Talking Citizen will hook into.

`model: ` The name of the model-type, defined before, the Citizen will have.

`talking: <chat | hologram> ` Should the NPC display it's text within the chat, or with a hologram.

`range: Integer` The range at which the NPC will be triggered if a player speaks within it.

`message-only-in-range: <true | false>` If enabled, when a player speak within the range of a Talking Citizen, player's message won't be sent to other players on the server, that are not within this range. It avoids having "ghost messages" from players that are talking to NPCs.


## Limiters Configuration

The name of the section (and so of the limiter) is the name of the model-type to which the limiter will apply.
If a player has reached the usage limits of a model, the deny-message will be send to him instead of generating a new answer.
If a player has multiple groups (e.g if he is a vip AND a super-vip), its limit will be the max limit of its group.

`  king:`
    `deny-message: "I'm busy right now, sorry."`
    `groups:`
      `default: 3`
      `vip: 5`
      `super-vip: 10`