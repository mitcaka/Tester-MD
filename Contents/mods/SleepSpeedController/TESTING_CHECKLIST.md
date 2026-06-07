# Testing Checklist

- One player sleeps and wakes normally.
- Two players sleep and wake normally.
- One player wakes while another remains asleep.
- One player disconnects while sleeping.
- One player dies while sleeping, if possible.
- Player gets interrupted while sleeping.
- Player moves around while the sleep icon is stuck.
- Server time speed returns to normal when nobody is sleeping.
- Server does not reset speed while someone is genuinely sleeping.
- No log spam with `Debug = false`.
- With `Debug = true`, server logs show tracking, cleanup, and reset reasons.
- Vehicle sleep still works and does not leave the server in fast-forward after wake.
