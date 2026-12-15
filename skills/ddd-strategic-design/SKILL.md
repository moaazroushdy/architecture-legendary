# ddd-strategic-design

Bounded contexts, ubiquitous language, context map, core/supporting/generic subdomains.

Start from business capabilities, not tables or screens. One term = one meaning inside a context; 'customer' in Billing != 'customer' in Support. Classify subdomains: Core (build rich, DDD tactical), Supporting (build simple), Generic (buy/use framework: auth, email, payments). Draw the context map: upstream/downstream, anti-corruption layer where a foreign model would pollute yours, published language for integration events. Module = bounded context by default; microservice is a deployment decision made later with evidence.

## Verification
- Evidence named for every claim; assumptions labelled.
- Ripple report + council decision recorded before irreversible choices.
- Boundary gates green in CI before merge.
