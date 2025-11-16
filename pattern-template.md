# Pattern Name  
**Category:** (e.g. Vaults, AMM, Lending, Oracle, Signatures…)  
**Difficulty:** Low / Medium / High  
**Tags:** (share inflation, stale price, mis-accounting, rounding…)

---

## 🧩 Summary (2–3 sentences)
Short explanation of the attack idea.

---

## 🎯 Core Idea  
- What assumption does this pattern break?
- What invariant does the attacker violate?

---

## 🔍 Where This Appears  
List the systems where this pattern can show up:

- Vaults using pricePerShare  
- Lending protocols relying on oracle freshness  
- AMMs using reserve ratios  
- etc…

---

## 🧨 Requirements for Exploitation  
State conditions that must be true for the exploit to work:

- pricePerShare uses `balanceOf(vault)`  
- rewardIndex does not track per-user updates  
- oracle updates are delayed  
- signature nonce reused  
- bridge message not tracked  

---

## 🧠 Attack Mechanics (Step-by-step)
Explain how the attack works:

1. Attacker donates tokens  
2. Vault recalculates pricePerShare  
3. Attacker deposits small amount  
4. Withdraws inflated shares

(Be as clear as possible.)

---

## 🧪 PoC Outline (How to test this)
Give a Foundry/Hardhat outline:

- setup  
- attacker steps  
- expected outcome  
- invariants broken  

(Not full PoC — just the *flow*.)

---

## 🏆 Real World Examples  
Link to (or name):

- famous hacks  
- contest bugs  
- production issues  

Helps you map patterns to reality.

---

## 🛡 Defenses / Fixes  
- track internal accounting  
- use TWAP price  
- require per-user nonce  
- check message replay  
- validate balance changes  

---

## 📏 Severity  
- Critical / High / Medium  

Why?

---
