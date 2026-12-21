# NIPs
The key words "RAW", "DRAFT", "STABLE", "DEPRECATED", and "RETIRED" in this document are to be interpreted as described in NIP-1962.

## Event Kinds (implemented)
* `31108` Microsubjective Blockchain (MSB) State [STATUS: DRAFT]
	* MSB Ruleset used by Nostrocket: `MSBR3340` 
	* MSB Ruleset for SEC composition: `MSBR334001` — a Rover is an SEC that is part of a larger SEC, see `MSBR334001.md`

### Rocket Income [RAW]
* `30078` [Rocket Income Snapshot](RocketIncome.md) (NIP-78): a replaceable report referenced by the Rocket head.

### Problem Tracker [RAW]
* `31971` Problem Tracker Event (NIP-1971, see `Problems.md`) [STATUS: DRAFT]
	* a Rocket's problem statement is its `ignition` event's `problem` tag, see `MSBR334000.md`
* `31969` Solution Module (NIP-1969, see `Modules.md`) [STATUS: RAW]
	* a module answers one problem, belongs to a Rocket, and graduates into a Rover, see `Modules.md`

### Merits [DRAFT]
* `1409` Merit Request
* `1410` Vote to approve or reject a merit request
* `1411` Merit Request Approval Proof (not to be published)
* `1412` Request for Sponsorship / Auction of Merit Request
* `1413` Association of Bitcoin address with npub
 
### Products
* `1908` Product Listing