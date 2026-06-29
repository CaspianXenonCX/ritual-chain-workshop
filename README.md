# Privacy-Preserving AI Bounty Judge

## Overview

This project implements a commit-reveal workflow for a bounty system on EVM-compatible blockchains. Instead of submitting plaintext answers directly, participants first submit a cryptographic commitment. After the submission deadline has passed, they reveal their answer and salt. The contract verifies the reveal before making the submission eligible for AI judging. This approach prevents participants from copying or modifying other submissions before the judging phase.

## Lifecycle

### 1. Create Bounty
The bounty owner creates a bounty by specifying:
- Title
- Rubric
- Reward
- Submission deadline
- Reveal deadline

### 2. Submit Commitment
Participants compute a commitment using:

```solidity
keccak256(abi.encodePacked(answer, salt, msg.sender, bountyId))
```

Only this commitment hash is submitted on-chain using:

```solidity
submitCommitment(uint256 bountyId, bytes32 commitment)
```

No plaintext answer is revealed during this phase.

### 3. Reveal Answer
After the submission deadline, participants reveal their answer and salt using:

```solidity
revealAnswer(uint256 bountyId, string calldata answer, bytes32 salt)
```

The contract recomputes the hash and verifies that it matches the stored commitment.

### 4. AI Judging
After the reveal period ends, the bounty owner calls:

```solidity
judgeAll(uint256 bountyId, bytes calldata llmInput)
```

Only successfully revealed submissions are eligible for AI evaluation.

### 5. Finalize Winner
Once judging is complete, the owner selects the winner using:

```solidity
finalizeWinner(uint256 bountyId, uint256 winnerIndex)
```

The reward is then transferred to the winning participant.

---

# Test Plan

The following scenarios were tested:

### Valid Reveal
- Submit a commitment.
- Reveal using the correct answer and salt.
- Verify the reveal succeeds.

### Duplicate Commitment
- Attempt to submit two commitments from the same address.
- Verify the transaction reverts.

### Invalid Reveal
- Reveal using an incorrect answer or salt.
- Verify the transaction reverts.

### Early Judging
- Attempt to call `judgeAll()` before the reveal deadline.
- Verify the transaction reverts.

### Revealed Submission Counting
- Submit multiple commitments.
- Reveal only one submission.
- Verify only revealed submissions are counted for judging.

---

# Architecture Note

## Commit-Reveal Design

### On-chain
The blockchain stores:
- Bounty metadata
- Commitment hashes
- Participant addresses
- Submission and reveal deadlines
- Revealed answers
- AI review results
- Winner information

### Off-chain
Before the reveal phase, only the participant knows:
- The plaintext answer
- The secret salt

Only the commitment hash is stored on-chain until the participant reveals.

## Ritual-Native Hidden Submission

A stronger privacy model would use Ritual's Trusted Execution Environment (TEE).

### On-chain
The blockchain stores:
- Encrypted submissions
- Bounty metadata
- Participant addresses
- Deadlines

### Off-chain
Plaintext answers exist only:
- On the participant's device before encryption.
- Inside Ritual's TEE during decryption and AI evaluation.

Outside the TEE, plaintext answers are never publicly exposed.

### Batch AI Judging

After the submission or reveal phase, Ritual's TEE decrypts all valid submissions and sends them to the LLM in a single batch. The LLM evaluates every submission together and returns rankings or scores, allowing only the final results to be written back on-chain.

---

# Reflection

A bounty system should keep the bounty details, reward, deadlines, and judging criteria public so that participants clearly understand the rules. Individual submissions should remain hidden until the submission period has ended to prevent copying and strategic modifications. AI is well suited for evaluating submissions consistently against a predefined rubric and handling many submissions efficiently. Human reviewers should define the judging rubric, review exceptional cases, and resolve disputes when necessary. Combining a commit-reveal workflow with AI judging improves fairness by ensuring every participant commits independently before any answers become visible. This approach balances transparency, privacy, and scalability while reducing opportunities for plagiarism.
