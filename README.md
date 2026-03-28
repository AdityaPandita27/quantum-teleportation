# Quantum Teleportation

Quantum teleportation transfers the exact state of a qubit from 
one qubit to another using entanglement and classical communication, 
without physically moving the qubit itself.

## How It Works

1. **Prepare** — Alice has a qubit in state |ψ⟩ she wants to send to Bob
2. **Entangle** — Alice and Bob share an entangled Bell state between 
   two qubits — this is their quantum channel
3. **Alice's operations** — Alice applies CNOT and H gates to her 
   qubits, then measures them, getting 2 classical bits
4. **Bob's corrections** — Alice sends her 2 classical bits to Bob, 
   who applies X and/or Z gates based on them. His qubit is now 
   in exactly the same state as Alice's original qubit

## Why The Original Qubit Is Destroyed

The no-cloning theorem states you cannot copy an unknown quantum 
state. Teleportation respects this — Alice's qubit is measured 
and destroyed before Bob receives the state. Two copies never 
exist simultaneously.

## Tests

- **Test 1 — Teleporting |1⟩:** Bob's qubit measured as 1 
  exactly 1000/1000 times ✓
- **Test 2 — Teleporting superposition:** Bob's qubit measured 
  ~50/50 confirming the superposition was teleported correctly ✓

## Installation

pip install qiskit qiskit-aer numpy

## Requirements
- Python 3.8+
- Qiskit 2.0+
- Qiskit-Aer 0.17+
- NumPy