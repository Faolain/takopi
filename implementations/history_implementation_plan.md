# MessageHistory API Implementation Plan

## Objective

Add a transport-agnostic message history capability to Takopi so command backends can query recent conversation history without depending on transport internals.

Primary target outcomes:

- `summary`-style features work across transports (Discord first, Telegram next).
- History access is exposed through `CommandContext` capabilities, not transport-specific handlers.
- Transport-specific message-fetching logic is isolated in provider implementations.

## Current State

- Takopi command plugins run through `CommandContext` (`src/takopi/commands.py`).
- `CommandContext` currently has no history capability.
- Telegram and Discord command dispatch each construct `CommandContext` independently.
- Discord currently implements `/summary` directly in transport handlers (in `takopi-discord`), with local history helper logic.

## Proposed Architecture

### 1. Core capability interface (Takopi)

Add a history capability module:

- `src/takopi/history.py`

Types:

- `HistoryMessage` dataclass (normalized, transport-agnostic)
- `MessageHistoryQuery` dataclass (optional but recommended to stabilize query shape)
- `MessageHistoryProvider` protocol

Suggested minimal contract:

```python
@dataclass(frozen=True, slots=True)
class HistoryMessage:
    id: str
    author_id: str
    author_name: str
    timestamp: datetime
    content: str
    is_bot: bool
    link: str | None
    thread_id: str | None
    channel_id: str

class MessageHistoryProvider(Protocol):
    async def fetch(
        self,
        *,
        channel_id: str,
        thread_id: str | None = None,
        since: datetime | None = None,
        before: datetime | None = None,
        limit: int = 500,
        include_bots: bool = False,
    ) -> list[HistoryMessage]: ...
```

### 2. CommandContext capability wiring (Takopi)

Extend `CommandContext` in `src/takopi/commands.py`:

- Add `history_provider: MessageHistoryProvider | None = None`

Compatibility rule:

- Existing plugins continue to work unchanged.
- New history-aware plugins check `ctx.history_provider is not None`.

### 3. Public API exports (Takopi)

Expose new history types from:

- `src/takopi/api.py`

Export list updates:

- `HistoryMessage`
- `MessageHistoryProvider`
- `MessageHistoryQuery` (if used)

### 4. Transport-specific provider adapters

#### Discord (`takopi-discord`)

Add provider implementation:

- `src/takopi_discord/history_provider.py`

Responsibilities:

- Call Discord API/history iterators
- Normalize to core `HistoryMessage`
- Apply filtering/limits and safe defaults
- Return transport-agnostic data only

Inject into command dispatch path:

- `src/takopi_discord/commands/dispatch.py`

#### Telegram (`takopi`)

Add provider implementation:

- `src/takopi/telegram/history_provider.py`

Inject into Telegram command dispatch:

- `src/takopi/telegram/commands/dispatch.py`

Note:

- Telegram history semantics may differ by chat permissions and topic context; normalize behavior in provider and document constraints.

## Rollout Phases

## Phase 0: Interface + plumbing (no feature migration)

Tasks:

1. Add `src/takopi/history.py`.
2. Update `CommandContext` with optional `history_provider`.
3. Export types in `src/takopi/api.py`.
4. Add unit tests for type-level and context construction compatibility.

Acceptance:

- No behavior change for existing commands/transports.
- All existing tests pass without plugin modifications.

## Phase 1: Discord provider + command dispatch wiring

Tasks:

1. Implement `takopi_discord` provider adapter.
2. Inject provider in Discord `CommandContext`.
3. Add tests for normalization, filtering, and options handling.

Acceptance:

- Discord command plugins can fetch history through `ctx.history_provider`.
- Existing Discord command behavior remains unchanged.

## Phase 2: Telegram provider + command dispatch wiring

Tasks:

1. Implement Telegram provider adapter.
2. Inject provider in Telegram `CommandContext`.
3. Add tests for thread/topic/channel mapping and permission fallbacks.

Acceptance:

- Telegram command plugins can call same history API.
- Transport-specific differences are documented and deterministic.

## Phase 3: Summary feature migration to plugin

Tasks:

1. Create a command backend plugin (`summary`) that uses `ctx.history_provider`.
2. Keep prompt construction and summarization logic plugin-side.
3. In Discord transport, deprecate/remove built-in `/summary` implementation after plugin path is validated.

Acceptance:

- `/summary` logic no longer depends on Discord handler internals.
- Equivalent behavior in Discord and Telegram with transport-specific fetch behavior hidden behind provider.

## Phase 4: Follow-on history-based commands

Candidate commands:

- `/catchup`
- `/actions`
- `/retro`

Goal:

- Reuse provider and formatting helpers without transport patches.

## Data and Behavior Policies

Define once, enforce in providers (or shared helper):

- Default max limit and hard cap (e.g., 200 default, 500 hard cap)
- Bot/system-message filtering defaults
- Redaction policy hooks (optional future work)
- Timestamp normalization (UTC)
- Link population best effort (`None` when unavailable)

## Error Handling Contract

Provider should surface a stable set of failure modes:

- Permission denied
- Unsupported context (transport limitation)
- Temporary API failure/rate limit

Recommendation:

- Define typed exceptions in `src/takopi/history.py` for stable plugin-side handling.

## Testing Plan

Takopi core:

- `CommandContext` backward compatibility tests
- API export tests

Discord provider:

- Unit tests for message normalization
- Include/exclude bots tests
- Time window and limit tests
- Permission failure tests

Telegram provider:

- Topic/thread resolution tests
- Filtering/limit tests
- Missing-history capability path tests

Plugin integration:

- `summary` plugin tests with fake provider
- End-to-end transport dispatch tests ensuring provider injection

## Migration Notes for Existing Discord `/summary`

Current Discord-native pieces (history fetch + prompt builder) should be split as:

- Provider concerns -> `history_provider.py`
- Prompt/rendering concerns -> command backend plugin

Temporary bridge option:

- Keep built-in `/summary` while plugin is introduced.
- Add a feature flag/config switch to test plugin path in production.
- Remove built-in implementation after parity checks.

## Risks and Mitigations

- Risk: Transport history semantics differ.
  - Mitigation: Normalize output contract and document edge cases per transport.

- Risk: Plugin authors assume provider always exists.
  - Mitigation: Keep `history_provider` optional and require graceful fallback.

- Risk: Large history requests overwhelm model context.
  - Mitigation: enforce limits and add chunking strategy in plugin.

## Deliverables Checklist

- [ ] `src/takopi/history.py` (core contract + optional exceptions)
- [ ] `src/takopi/commands.py` (`CommandContext.history_provider`)
- [ ] `src/takopi/api.py` exports
- [ ] `src/takopi/telegram/history_provider.py`
- [ ] `src/takopi/telegram/commands/dispatch.py` wiring
- [ ] `takopi-discord/src/takopi_discord/history_provider.py`
- [ ] `takopi-discord/src/takopi_discord/commands/dispatch.py` wiring
- [ ] `summary` command backend using provider
- [ ] Docs update for plugin capabilities
- [ ] Full test coverage for core + transports + plugin

