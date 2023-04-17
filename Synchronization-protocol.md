# Protocol

## Timeslots

Sync | Slot 0 | Slot 1 | ... | Slot n | Sync | Slot 0 | ...
---- | ------ | ------ | --- | ------ | ---- | ------ | ---
(1)  | (2)    | (2)    | (2) | (2)    | (1)  | (2)    | (2)

## Message Data

  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23
----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----
  A |  A |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |    |

```plain
A: Message Type
```

### Message type

```plain
00: Control
01: Data
10: Long Data
11: Reserved
```

## Sync messages (1)

  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23
----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----|----
  0 |  0 |    |    |    |    |  S |  S |  T |  T | TD | TD | TD | TD | TD | TD | TD | TD | TD | TD | TD | TD | TD | TD

```plain
S: Slot Count
T: Timeslot state [2-16 bits depending on S]
D: Data bit [0-14 bits depending on 16-S]
```

### Slot count

```plain
00:  2 timeslots, 14 data bits
01:  4 timeslots, 12 data bits
10:  8 timeslots,  8 data bits
11: 16 timeslots,  0 data bits
```

### Timeslot state

The timeslot state bits show which timeslots are in use. If a client wants to start communicating, he has to send a request(TODO) in a free timeslot. The server will then respond in that same timeslot to approve the communication request (see communication protocol(TODO)).

> (maybe?) The server starts with a small number of timeslots. If all timeslots are in use, the number is increased to the next level.

### Data bits

Bits not used by the timeslot state can be used to broadcast data to all clients (depending on number of timeslots).
