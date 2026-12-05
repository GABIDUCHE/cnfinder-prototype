# CNFinder Prototype

A personal web prototype that shows how a product link from a marketplace can be converted into a format accepted by a selected shopping agent. Its current interface presents one example product and changes the destination link when the agent selection changes.

## Features and architecture

- React renders the product card and stores the selected agent.
- A TypeScript helper parses marketplace host and item identifiers and builds the selected destination URL.
- A local JSON catalog supplies the product, metadata and picture. Vite builds the client bundle.

Local catalog → React product card → TypeScript URL adapter → outbound link.

## Setup and verification

In the local source checkout, install the pinned npm dependencies with `npm ci`, run `npm run build` and use `npm run preview` to serve the static build. The current source was built in an isolated copy using a fictional product, an original illustration and a synthetic item ID. I selected a different agent in the browser and verified that the link changed and preserved the item identifier. The check stops before visiting checkout or testing the providers.

**Status.** Early local prototype, with a single product view. Potential improvements include a clearer error state for unsupported or malformed URLs and automated adapter tests. Provider compatibility and availability should be checked independently for each link format.

