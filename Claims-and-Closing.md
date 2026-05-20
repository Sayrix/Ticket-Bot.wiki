Ticket-Bot supports optional claim workflows and configurable close behavior.

## Claim Settings

```ts
claims: {
  enabled: true,
  mode: "soft",
  showButtons: true,
  allowUnclaim: true,
  nameWhenClaimed: "{ticketNumber}-claimed-{claimerUsername}",
  categoryWhenClaimed: "444444444444444444",
  takeoverMode: "roles",
  takeoverRoleIds: ["555555555555555555"]
}
```

| Field | Purpose |
| --- | --- |
| `enabled` | Enables `/claim`, `/unclaim`, and claim buttons. |
| `mode` | Controls how claims affect closing. |
| `showButtons` | Adds claim/unclaim buttons to ticket welcome messages. |
| `allowUnclaim` | Lets the current claimer release the ticket. |
| `nameWhenClaimed` | Optional channel rename template after claiming. |
| `categoryWhenClaimed` | Optional category move after claiming. |
| `takeoverMode` | Controls who can take over an existing claim. |
| `takeoverRoleIds` | Roles allowed to take over when `takeoverMode` is `roles`. |

## Claim Modes

| Mode | Behavior |
| --- | --- |
| `soft` | Staff can claim tickets, but closing does not require a claim. |
| `strict` | A ticket must be claimed before it can be closed, and only the current claimer can close it. |
| `display-only` | Claim state is shown, but close rules do not change. |

## Takeover Modes

| Mode | Behavior |
| --- | --- |
| `disabled` | Nobody can take over an already claimed ticket. |
| `staff` | Any configured staff member can take over. |
| `roles` | Only members with `takeoverRoleIds` can take over. |

## Close Settings

```ts
close: {
  staffOnly: true,
  dmUserOnClose: true,
  askForReason: true,
  showCloseButton: true,
  deleteChannelOnClose: false,
  createTranscript: true,
  closeTicketCategoryId: "666666666666666666",
  dmMessage: "tickets/ticket-closed-dm",
  channelMessage: "tickets/ticket-closed"
}
```

| Field | Purpose |
| --- | --- |
| `staffOnly` | If true, only ticket staff can close tickets. |
| `dmUserOnClose` | Sends the opener a DM after close. |
| `askForReason` | Shows a modal asking for close reason. |
| `showCloseButton` | Adds close button to ticket welcome messages. |
| `deleteChannelOnClose` | Deletes the ticket channel after closing. |
| `createTranscript` | Uploads a transcript through ticket.pm. |
| `closeTicketCategoryId` | Moves closed tickets to this category when not deleting. |
| `dmMessage` | Default close DM template reference. Ticket types can override it with the `ticketTypes.<type>.close.dmMessage` config key. |
| `channelMessage` | Default closed-channel template reference. Ticket types can override it with the `ticketTypes.<type>.close.channelMessage` config key. |

## Close Flow

When a ticket is closed, the bot:

1. Checks whether the channel is an open ticket.
2. Checks staff and claim rules.
3. Collects a close reason if enabled.
4. Marks the ticket closed in the database immediately.
5. Disables ticket action buttons.
6. Removes opener/invited-user access when the channel is kept.
7. Starts transcript creation if enabled.
8. Moves the channel to the closed category or deletes it.
9. Posts a close summary and optionally DMs the user.
10. Sends audit logs if enabled.

If transcript creation takes longer than 15 minutes, the close flow continues and the transcript may be unavailable.

## Closed Ticket Deletion

When `deleteChannelOnClose` is `false`, the bot keeps the channel and posts a close summary with a delete button. Staff can delete the closed ticket later.

