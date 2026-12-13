# Stock Knock

A daily WhatsApp market brief: today's TASE, NYSE and NASDAQ hours in Israel time, holidays included, plus quotes on a personal watchlist. A personal tool, in daily use. Built with Claude Code in September 2026.

## What it does

Two messages a day, Monday to Friday:

- **10:00 Israel.** Today's schedule for all three exchanges. TASE is one minute into its session, so its opening prints are live. US names carry yesterday's close, plus ES and NQ futures as the overnight read.
- **15:00 Israel.** Real US pre-market, 90 minutes before the New York open.

## Design decisions

### Two messages, not one

Israel runs 7 hours ahead of New York, so 10:00 in Israel is 03:00 in New York. US pre-market data starts at 04:00 New York time. A single 10:00 message can't contain real pre-market data in summer or winter, so the US half moved to 15:00.

### 15:00, not 15:30

Israel and the US change clocks on different dates, a few weeks apart in autumn and spring. For about a week each time, the gap is 6 hours instead of 7. At 15:30 the message would land on the opening bell in those weeks. 15:00 is 08:00 in New York normally and 09:00 in the gap weeks, which is pre-market either way.

### Loud failures, never wrong numbers

Free market data fails quietly. During testing, one ETF returned a price stamped ten months earlier, with no error and no warning. So every quote carries its own timestamp:

- a stale quote renders as `n/a (stale 316d)`, never as a price
- a ticker that won't resolve renders as `n/a`
- a failed run sends a "brief failed" alert, because a silent failure looks exactly like a quiet market day

Before trusting the watchlist, `check-tickers` reports which symbols actually price.

### No hardcoded market hours

Session times come from the `exchange_calendars` library, which already knows that TASE moved from Sunday-Thursday to Monday-Friday on 5 January 2026, that its Friday session closes at 13:50, and that the US half-closes the day after Thanksgiving. The scheduler fires Monday to Friday, then the script checks the real calendar and skips holidays like Yom Kippur and Thanksgiving.

NYSE and NASDAQ share one line because they kept identical hours on every session of 2026. The code still looks them up separately, so if they ever diverge the line splits instead of quietly hiding one.

## Changing the watchlist by text

Text the same WhatsApp number the brief comes from:

```
add EQNR              adds to the US list
add TSLA NVDA AAPL    several at once, space or comma separated
add ENRG.TA           .TA suffix routes it to TASE
add ES=F              =F routes it to futures
remove AAPL           rm / delete also work
list                  shows all three lists
help
```

- Up to 20 tickers per message. Each is validated against the data source before it's saved, so a ticker that won't price is refused with a reason instead of showing `n/a` every morning after.
- The reply names what was added, what was already there and what was refused, so a partial success never reads as a full one. A message containing anything that isn't a ticker is refused entirely rather than half-applied.
- Case doesn't matter, and a leading `$` or trailing full stop is stripped, because this gets typed on a phone.
- Changes are committed to the watchlist file in git, so an edit from the phone lands in the history exactly like one made in an editor.

**Security:** only the owner's number is obeyed. Anything from another sender is ignored with no reply, so an unknown sender learns nothing about what the number does. There is no webhook: the server polls for new messages hourly, so remote control adds no inbound attack surface.

## Working within WhatsApp's rules

A scheduled message falls outside WhatsApp's 24-hour customer service window, so it must go out as a pre-approved message template.

- **One-line variables.** Template variables can't contain newlines, tabs or long runs of spaces, or the send is rejected. So the line breaks live in the template's fixed body, every variable is one line, and a test enforces it.
- **Templates generated from code.** Template bodies are created by one command straight from the rendering code, so the template and the code that fills it can't drift apart. A mismatch would be silent: the message would arrive with the wrong value in the wrong slot.
- **The whole watchlist packs into one variable**, so tickers can be added or removed without getting the template re-approved.

### Getting the cheaper category

Meta classifies each template as Utility or Marketing, and Marketing costs more and has per-user delivery limits. The first submission used placeholder sample values, and both briefs were classified as Marketing. Resubmitting with real exchange hours and real quotes as samples moved the morning brief to Utility immediately. The code now refuses to submit a template with placeholder samples.

The pre-market brief stayed Marketing. It is almost entirely quotes, so it reads as a price digest, and the classification is defensible.

## Lessons from the build

- **A scheduler setting that silently did nothing.** A separate time zone line in the scheduler config looked right but isn't a valid setting in this version, so it was ignored and every message fired on UTC, 3 hours late. The fix was writing the time zone inside each schedule, which also follows Israeli daylight saving on its own.
- **Account gates that only show up when you send.** A paid messaging account also needs an approved business profile before any send works. The `check-twilio` command now reports that directly instead of letting it surface as a failed send.

## Testing

```
./tests/run_all.sh                    # 145 offline tests
python -m brief morning --dry-run     # print the exact message, send nothing
python -m brief morning --date 2026-11-27 --dry-run   # pretend it's a holiday or half day
```

`--dry-run` renders the exact message without sending it, and `--date` makes it possible to check a holiday or half day without waiting for one.

## Limits

- **No real-time TASE.** There's no free real-time source for it, and the free data is delayed and sometimes repeats a close across two days. TASE numbers are indicative.
- **Depends on an unofficial data source.** The quote library scrapes rather than using a supported API, which is why every failure is designed to be loud.

## Layout

| File | What it does |
|---|---|
| `brief/calendars.py` | Session times for all three exchanges, converted to Israel time |
| `brief/quotes.py` | Fetching quotes, staleness checks, filtering bad data |
| `brief/render.py` | Template variables and the one-line rule |
| `brief/send.py` | Messaging and console backends |
| `brief/cli.py` | `morning`, `premarket`, `check-tickers`, `check-twilio`, `alert` |
| `brief/commands.py` | Watchlist commands by text: parsing, validation, git commit |
| `watchlist.toml` | The tickers |
| `tests/` | 145 offline tests |

Stack: Python, Twilio API (WhatsApp), yfinance, exchange_calendars, systemd timers on a self-managed Linux server.
