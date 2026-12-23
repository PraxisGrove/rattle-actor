# rattle-actor

Deterministic in-process `ActorSystem` with bounded FIFO mailboxes, dead letters & Erlang/OTP `Supervisor` restart trees — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_actor`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_actor_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
