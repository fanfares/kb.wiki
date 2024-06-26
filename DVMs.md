This page is for documenting DVM resources and knowledge.

## Resources

If you are new to DVMs, grokking these resources in order will be helpful:

1. NIP-90 DVMs: https://github.com/nostr-protocol/nips/blob/master/90.md
2. DVM Kind Definitions: https://github.com/nostr-protocol/data-vending-machines/tree/master/kinds
3. DVM official website. Describes different existing DVM types: https://www.data-vending-machines.org/
4. Nostr client to see DVM activity and interact with DVMs by creating jobs: https://vendata.io/jobs

### Building DVMs

- Coracle has a DVM framework called Nikabrik: https://github.com/coracle-social/nikabrik UPDATE: Moved into Welshman https://github.com/coracle-social/welshman
- Flim is an example DVM deployed with Nikabrik as a dependency: https://github.com/coracle-social/flim
  - from hodlbod: "see flim as an example. nikabrik can be imported then initialized with one or more handlers. no need to bind to sockets or anything, since it's all listening on relays"