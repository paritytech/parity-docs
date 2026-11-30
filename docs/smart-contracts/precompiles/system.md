---
title: Interact with the System Precompile
description: Learn how to use the System precompile to access core runtime functionality, cryptographic operations, and system utilities from your smart contracts.
short_description: Access core runtime functionality and cryptographic operations from smart contracts.
categories: Smart Contracts
---

# System Precompile

## Introduction

The System precompile provides access to essential runtime-level functionality that smart contracts frequently need. Located at the fixed address `0x0000000000000000000000000000000000000900`, it offers a comprehensive set of utilities, including:

- **Cryptographic operations**: BLAKE2 hashing, sr25519 signature verification, and ECDSA operations.
- **Account management**: Account ID conversions and balance queries.
- **Runtime queries**: Origin checks, code hash retrieval, and weight tracking.
- **Contract lifecycle**: Safe contract termination.

This precompile is particularly useful for contracts that need to interact with Polkadot-native cryptographic primitives or query runtime state information.

## Precompile Interface

The System precompile implements the `ISystem` interface, which is defined in the Polkadot SDK. The source code for the interface is as follows:

```solidity title="ISystem.sol"
--8<-- "https://raw.githubusercontent.com/paritytech/polkadot-sdk/refs/tags/{{dependencies.repositories.polkadot_sdk.version}}/substrate/frame/revive/uapi/sol/ISystem.sol"
```

For the complete implementation, refer to the [ISystem.sol](https://github.com/paritytech/polkadot-sdk/blob/62fa27df30d985600963fd5bcec1080e4c63fd4b/substrate/frame/revive/uapi/sol/ISystem.sol) file in the Polkadot SDK.

## Cryptographic Operations

### Compute BLAKE2-256 Hash

Computes the BLAKE2 256-bit hash of the provided input data. BLAKE2 is the native hashing algorithm used throughout the Polkadot ecosystem and is more efficient than SHA-256 for most operations.

```solidity
function hashBlake256(bytes memory input) external pure returns (bytes32 digest);
```

**Parameters:**

- **`input`**: The data to hash.

**Returns:**

- **`digest`**: The 32-byte BLAKE2-256 hash.

**Example usage:**

```solidity
ISystem system = ISystem(SYSTEM_ADDR);
bytes memory data = "Hello Polkadot!";
bytes32 hash = system.hashBlake256(data);
```

### Compute BLAKE2-128 Hash

Computes the BLAKE2 128-bit hash of the provided input data. This variant is useful when a shorter hash is acceptable for your use case.

```solidity
function hashBlake128(bytes memory input) external pure returns (bytes32 digest);
```

**Parameters:**

- **`input`**: The data to hash.

**Returns:**

- **`digest`**: The 16-byte BLAKE2-128 hash (returned as bytes32 with padding).

### Verify SR25519 Signature

Verifies a sr25519 signature. Sr25519 is the signature scheme used by most accounts on Polkadot and is essential for verifying signatures from Polkadot native wallets.

```solidity
function sr25519Verify(uint8[64] calldata signature, bytes calldata message, bytes32 publicKey) external view returns (bool);
```

**Parameters:**

- **`signature`**: The 64-byte signature to verify.
- **`message`**: The message that was signed.
- **`publicKey`**: The 32-byte public key.

**Returns:**

- **`bool`**: `true` if the signature is valid, `false` otherwise.

**Example usage:**

```solidity
ISystem system = ISystem(SYSTEM_ADDR);
uint8[64] memory sig = ...; // The signature bytes
bytes memory message = "Sign this message";
bytes32 pubKey = 0x...; // The sr25519 public key

bool isValid = system.sr25519Verify(sig, message, pubKey);
require(isValid, "Invalid signature");
```

### Convert ECDSA Public Key to Ethereum Address

Converts a compressed ECDSA public key to an Ethereum address. This is useful when working with Ethereum-style accounts, and you need to derive addresses from public keys.

```solidity
function ecdsaToEthAddress(uint8[33] calldata publicKey) external view returns (bytes20);
```

**Parameters:**

- **`publicKey`**: The 33-byte compressed ECDSA public key.

**Returns:**

- **`bytes20`**: The derived Ethereum address.

## Account Management

### Convert Address to Account ID

Converts an H160 Ethereum-style address to the native account ID format used by the runtime. This is crucial when contracts need to interact with runtime functionality that expects account IDs rather than addresses.

```solidity
function toAccountId(address input) external view returns (bytes memory account_id);
```

**Parameters:**

- **`input`**: The Ethereum address to convert.

**Returns:**

- **`account_id`**: The native account ID bytes.

!!!note
    If no mapping exists for the provided address, a fallback account ID will be returned.

**Example usage:**

```solidity
ISystem system = ISystem(SYSTEM_ADDR);
address ethAddr = 0x1234567890123456789012345678901234567890;
bytes memory accountId = system.toAccountId(ethAddr);
```

## Runtime Queries

### Check if Caller is Origin

Checks whether the immediate caller of your contract is the origin (the initial caller) of the entire call stack. This is useful for determining if your contract was called directly by a user or through another contract.

```solidity
function callerIsOrigin() external view returns (bool);
```

**Returns:**

- **`bool`**: `true` if the caller is the origin, `false` if called through another contract.

**Example usage:**

```solidity
ISystem system = ISystem(SYSTEM_ADDR);
require(system.callerIsOrigin(), "Must be called directly by user");
```

### Check if Caller is Root

Checks whether the caller is a root origin. Root origins have elevated privileges and can perform privileged operations. Note that if this returns `true`, `callerIsOrigin()` will also return `true`, as only the origin can be root.

```solidity
function callerIsRoot() external view returns (bool);
```

**Returns:**

- **`bool`**: `true` if the caller is root, `false` if the caller is a signed origin or another contract.

### Check if Origin is Root

Checks whether the origin of the entire call stack is root, regardless of how many contract or delegate calls lie between that origin and your contract. This is the equivalent of checking `tx.origin` for root.

```solidity
function originIsRoot() external view returns (bool);
```

**Returns:**

- **`bool`**: `true` if the top-level call was dispatched with a root origin, `false` otherwise.

!!!warning
    Use `callerIsRoot()` when your contract must only accept calls made directly by root, including contracts behind an upgradeable proxy. `originIsRoot()` also returns `true` when root calls an intermediate contract that then calls yours.

### Get Minimum Balance

Returns the existential deposit - the minimum balance required for an account to exist on the chain. Accounts with balances below this threshold are reaped (removed) from state.

```solidity
function minimumBalance() external view returns (uint);
```

**Returns:**

- **`uint`**: The minimum balance in the smallest unit of the native token.

**Example usage:**

```solidity
ISystem system = ISystem(SYSTEM_ADDR);
uint minBalance = system.minimumBalance();
require(msg.value >= minBalance, "Below existential deposit");
```

### Get Own Code Hash

Returns the code hash of the calling contract. This can be used for contract identity verification or to check if a contract has been upgraded.

```solidity
function ownCodeHash() external view returns (bytes32);
```

**Returns:**

- **`bytes32`**: The BLAKE2-256 hash of the contract's code.

### Get Weight Left

Returns the amount of computational resources (weight) remaining in the current execution context. Weight is Polkadot's measure of computational cost, consisting of two components:

```solidity
function weightLeft() external view returns (uint64 refTime, uint64 proofSize);
```

**Returns:**

- **`refTime`**: Remaining reference time (computational cycles).
- **`proofSize`**: Remaining proof size allowance (storage proof bytes).

Nested calls follow the [EIP-150](https://eips.ethereum.org/EIPS/eip-150) 63/64 rule: a call passes at most 63/64 of the remaining weight to the callee, and the caller keeps the rest. Because a call to the System precompile is a nested call, `weightLeft()` reports the weight available to the precompile call, which excludes the share the calling contract keeps.

**Example usage:**

```solidity
ISystem system = ISystem(SYSTEM_ADDR);
(uint64 refTime, uint64 proofSize) = system.weightLeft();
require(refTime > 1000000, "Insufficient weight remaining");
```

## Contract Lifecycle

### Terminate Contract

Transfers the calling contract's balance to a specified beneficiary and deletes the contract if the current transaction created it. This matches the behavior of the `SELFDESTRUCT` opcode as defined in [EIP-6780](https://eips.ethereum.org/EIPS/eip-6780).

```solidity
function terminate(address beneficiary) external;
```

**Parameters:**

- **`beneficiary`**: The address that receives the contract's balance.

The call has the following effects:

- The contract's balance is transferred to `beneficiary` immediately.
- The contract is deleted at the end of the transaction only if the same transaction created it. A contract created in an earlier transaction keeps its code and storage.
- The storage deposit is not refunded.

!!!warning
    This function reverts if called from:

    - A constructor
    - A static context
    - A delegate context

**Example usage:**

```solidity
ISystem system = ISystem(SYSTEM_ADDR);
address beneficiary = 0x1234567890123456789012345678901234567890;
// Sends the balance to beneficiary; deletes the contract only if this transaction created it
system.terminate(beneficiary);
```

## Interact with the System Precompile

To interact with the System precompile in the [Remix IDE](https://developers.polkadot.com/smart-contracts/dev-environments/remix/):

1. Create a new file called `ISystem.sol` in Remix.
2. Copy and paste the `ISystem` interface code into the file.

    ![](/images/smart-contracts/precompiles/system/system-precompile-01.webp)

3. Compile the interface using the **Compile** button at the top or press **Ctrl + S**.
4. In the **Deploy & Run Transactions** tab, select the `ISystem` interface from the contract dropdown.
5. Enter the precompile address `0x0000000000000000000000000000000000000900` in the **At Address** input field.
6. Select the **At Address** button to connect to the precompile.

    ![](/images/smart-contracts/precompiles/system/system-precompile-02.webp)

Once connected, you can interact with any of the System precompile functions directly through the Remix interface.

![](/images/smart-contracts/precompiles/system/system-precompile-03.webp)

## Conclusion

The System precompile provides essential building blocks for smart contracts that need to interact with Polkadot-native functionality. By offering access to cryptographic primitives, runtime queries, and system utilities, it lets contracts use runtime features that the EVM does not expose.

Whether you're building identity systems that verify sr25519 signatures, contracts that need precise weight management, or applications that interact with Polkadot's native account system, the System precompile offers the necessary tools to bridge the gap between smart contract logic and runtime functionality.

## Reference

- [ISystem.sol source code](https://github.com/paritytech/polkadot-sdk/blob/62fa27df30d985600963fd5bcec1080e4c63fd4b/substrate/frame/revive/uapi/sol/ISystem.sol)
- [Revive uapi directory](https://github.com/paritytech/polkadot-sdk/tree/62fa27df30d985600963fd5bcec1080e4c63fd4b/substrate/frame/revive/uapi)
