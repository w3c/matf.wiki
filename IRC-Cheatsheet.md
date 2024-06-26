## Start meeting

```bash
/invite zakim #matf
Zakim, start meeting
Zakim, this is MATF <date>
Meeting: MATF <date>
```

## Add to agenda

```bash
agenda+ <text> [<[name]>] # Add <text> as agenda item, optionally provide name (in square brackets)
zakim, agenda? # Show agenda
move to next agendum # Move to next agenda item
open agendum <number> # Open specific agenda item for discussion
```

## Select scribe

```bash
Zakim, nominate a scribe # Randomly selects a minute-taker
scribe: <name> # Set scribe
```

## Register attendance

```bash
regrets+ [<name>] # Register regrets, optionally provide name
present+ [<name>] # Register present, optionally provide name
```

## Register events

```bash
TOPIC: # Set topic
ACTION: # Set action
RESOLUTION: # Set resolution
```

## Ask questions

```bash
q+ [<name>] # Add question to queue, optionally provide one or more names
q? # Show queue
ack <name> # Acknowledge question of <name>

close the queue # Close queue
open the queue # Open queue
```

## Finish meeting

1. `Zakim, list participants`
2. `rrsagent, make minutes`
3. Click on url to check (`rrsagent set logs public`)
4. `rrsagent, bye` 
5. `zakim, bye`
6. Update W3 Calendar with minutes URL
7. Forward minutes URL to mailing list


More documentation available at: [Zakim IRC Teleconference Agent](https://www.w3.org/2001/12/zakim-irc-bot.html)