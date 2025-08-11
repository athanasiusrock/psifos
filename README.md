# Psifos

## Project Description

Psifos is a tamper-evident, offline-capable public voting system implemented using plain HTML and JavaScript. It is designed to enable transparent and verifiable elections without requiring a centralized backend, making it suitable for scenarios where trust and auditability are critical.

## Features

- Fully client-side: no server required to run the voting system.
- Tamper-evident vote recording using cryptographic hash chains.
- Offline capability: votes can be cast and stored locally.
- Transparent and auditable election results.
- Simple and lightweight implementation using plain HTML and JavaScript.
- Easy deployment via static hosting or decentralized platforms like IPFS.

## How It Works

Psifos uses a cryptographic hash chain to ensure the integrity and order of votes. Each vote is hashed together with the previous vote's hash, creating a chain that is tamper-evident. Any attempt to modify or remove a vote breaks the chain and can be detected immediately.

This design provides transparency and auditability, as anyone can verify the vote chain and confirm that votes have not been altered. The use of client-side technology allows the system to operate offline and store votes locally until they are published or shared.

## Usage Instructions

### Running Locally

1. Clone or download the Psifos repository.
2. Open the `index.html` file in a modern web browser.
3. Create a new election, configure options, and start collecting votes.
4. Votes are stored locally and can be exported or shared for verification.

### Deploying

- Psifos can be deployed as a static website on any web server or hosting service.
- For decentralized deployment, the project supports hosting on IPFS (InterPlanetary File System):
  - Upload the project files to IPFS.
  - Share the IPFS hash to allow participants to access the voting system without a central server.

## Roadmap

- Multi-device synchronization to enable vote collection across multiple devices.
- Anchoring vote chains on decentralized networks such as Nostr and IPFS for enhanced transparency.
- Bitcoin blockchain timestamping for immutable proof of vote chain existence.
- Improved user interface and accessibility features.
- Support for advanced cryptographic voting protocols.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
