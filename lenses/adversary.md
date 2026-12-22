# Lens: adversary

The concern: how does a dishonest participant get a good reputation they did
not earn, or damage one they do not own?

## Questions

- Starting over: what does it cost to discard a bad identity and start a new
  one? What does the new identity start with?
- Fake feedback: can one party create buyers to praise itself, or to attack a
  competitor? What ties feedback to a real transaction?
- Collusion: can a group of sellers rate each other up?
- Parent abuse: can a parent issue children to launder reputation, or drop a
  bad child to protect itself?
- Bait and switch: can a seller build a reputation in one scope and spend it
  in another?
- Key theft: what happens to the reputation when a certificate's key is
  stolen?

## Constraints

- Assume identities are cheap to create unless the design makes them costly.
- Assume automated attackers. An agent can create thousands of identities
  and transactions.

## Evidence standard

For each defense, name the attack it stops and the attack it does not stop.
"Hard to fake" is not a defense; state the cost to the attacker.
