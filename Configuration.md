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

  model-name: The name of the model type and of the section.

    provider: <openAI | anthropic> Which LLM provider this model should use ? Default: openAI.

    visibility: <shared|private> Shared models have one memory shared with all users, and display the messages with all users within their range. Private models keep a separate conversation per user and will only send their answer to the triggering player. Default: private

    persistent: <true | false> Should the model have a memory ? Default: true

    prefix: <String>" The prefix of the model, for example its name.

    system-prompt: <String>" most important part : how will the model act.

    temperature: [0;2] What sampling temperature to use, between 0 and 2. Higher values like 0.8 will make the output more random, while lower values like 0.2 will make it more focused and deterministic.

    max-tokens: Integer The maximum number of tokens that can be generated in the chat completion.

    frequency-penalty: [-2;2] Number between -2.0 and 2.0. Positive values penalize new tokens based on their existing frequency in the text so far, decreasing the model's likelihood to repeat the same line verbatim.

## NPC (Talking Citizens) Configuration

`  npc-name:` Whatever you want the talking citizen name to be.
    `citizen-id:` The ID of the Citizens to which hook the model into (you can get it with /npc in game)
    `model: ` The name of the model-type, defined before in the config the npc will have.
    `talking: `
    `range: 20`
    `message-only-in-range: true`


## Limiters Configuration
