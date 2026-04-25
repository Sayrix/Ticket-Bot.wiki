# Custom Messages

Ticket-Bot message templates live in the `messages/` directory. Config values reference them without the `messages/` prefix or file extension.

Example:

```ts
message: "tickets/open-panel"
```

This resolves to:

```text
messages/tickets/open-panel.ts
```

## Template Types

Templates export a Discord message payload object or a function that returns one.

Simple object:

```ts
export default {
  content: "Hello from Ticket-Bot"
};
```

Function:

```ts
export default ({ LL }) => ({
  content: LL.tickets.templates.open_panel.description()
});
```

Templates can use:

- `content`
- `embeds`
- `components`
- `flags`
- `allowed_mentions`
- `useComponentsV2`

## Classic Messages vs Components V2

Classic messages can use `content` and `embeds`.

Components V2 messages use component types such as containers and text displays. When Components V2 is enabled:

- Do not use `content`.
- Do not use `embeds`.
- Put visible text inside components.

Ticket-Bot automatically adds the Components V2 flag when V2 components are detected or `useComponentsV2` is true.

## Slots

Slots let Ticket-Bot inject runtime controls into your template.

Panel opener slot:

```ts
createPanelOpenerSlot()
```

Ticket runtime text slot:

```ts
createRuntimeTextSlot()
```

Generic action slot:

```ts
createMessageSlot("actions")
```

Common behavior:

- Panel opener controls are inserted into the `panel-opener` slot.
- Claim, unclaim, close, and delete buttons are inserted into the `actions` slot.
- Runtime welcome content can be inserted into the `runtime-text` slot.

If a slot is missing, Ticket-Bot appends the controls in a safe fallback location.

## Ticket Open Tokens

Ticket open and welcome templates can use:

- `{channelId}`
- `{claimStatus}`
- `{claimerId}`
- `{claimerMention}`
- `{createdByMention}`
- `{reason}`
- `{reason1}`, `{reason2}`, etc.
- `{staffMentions}`
- `{ticketNumber}`
- `{ticketTypeKey}`
- `{ticketTypeName}`
- `{userId}`
- `{username}`
- `{closeButtonCustomId}`

## Close Tokens

Close channel and DM templates can use:

- `{channelId}`
- `{claimStatus}`
- `{claimerId}`
- `{claimerMention}`
- `{closerId}`
- `{closerMention}`
- `{closerName}`
- `{reason}`
- `{transcriptStatus}`
- `{transcriptUrl}`
- `{userId}`
- `{deleteButtonCustomId}`

## Safe Customization Rules

- Keep custom IDs provided by tokens when creating buttons used by the bot.
- Do not hardcode private tokens or secrets in message templates.
- Keep template references inside the `messages/` directory.
- Use TypeScript files when you want typed imports and helpers.
- Restart the bot after changing templates so panels and future ticket messages use the new content.

## Example: Custom Billing Welcome

Create:

```text
messages/tickets/ticket-opened-billing-custom.ts
```

Then configure:

```ts
ticketTypes: {
  billing: {
    message: "tickets/ticket-opened-billing-custom"
  }
}
```

Restart the bot. Existing ticket welcome messages are not automatically rewritten unless a workflow such as claim sync edits them.

