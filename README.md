# e--BRIDGE-CBDC-CROSS-BORDER-SETTLEMENT-CORRIDOR
A simulated cross-border payment corridor demonstrating real-time Digital Rupee (e₹) to Digital Dirham (dAED) settlement with built-in regulatory compliance, FX automation, and atomic settlement — addressing the $2 trillion cross-border payments market.

INDIAN ZONE
e₹ LEDGER
▸
RBI Regulatory Node
▸
KYC Registry (Basic / Full / Corporate)
▸
AML Filters & Sanctions Screening
▸
Tiered Transaction Limits
BRIDGE LAYER
CORRIDOR HUB
▸
FX Oracle (Live INR/AED Rate)
▸
Atomic Swap Coordinator
▸
Travel Rule Compliance Gateway
▸
Settlement Finality Engine
UAE ZONE
dAED LEDGER
▸
CBUAE Regulatory Node
▸
KYC Registry & Verification
▸
AML Filters & Sanctions Screening
▸
Cross-border Mint Authorization
SETTLEMENT FLOW
01
INITIATION
User enters e₹ amount, FX Oracle calculates dAED equivalent

02
LOCK
e₹ funds locked on India ledger, India node contracts

03
BRIDGE TX
Data packet transmitted from India node to Bridge layer

04
SCREENING
TravelRuleVerifier performs sanctions & KYC checks

05
SETTLEMENT
dAED minted on UAE ledger, balances update atomically

06
FINALITY
Settlement certificate generated, audit trail recorded

KEY FEATURES
ATOMIC SETTLEMENT
Either both transfers succeed or both fail — no partial states.
REGULATORY SANDBOX
Built-in sanctions screening and FATF Travel Rule compliance.
REAL-TIME FX
Live INR/AED rates from currency API with automatic fallback.
COMPLETE AUDIT TRAIL
Every state change logged: Lock → Screen → Mint → Settle.
TIERED KYC LIMITS
Different transaction limits based on KYC level (Basic/Full/Corporate).
TECHNICAL STACK
FRONTEND
React + TypeScript + Tailwind CSS
ANIMATION
Framer Motion — Spring & Quint Bezier
FX DATA
Fawaz Ahmed Currency API (Live)
DESIGN SYSTEM
Sovereign Dual-Tone (Saffron / Emerald)
ARCHITECTURE
Dual Ledger + Bridge Coordinator Pattern
COMPLIANCE
FATF Travel Rule + UN Sanctions Screening (Simulated)
DEVELOPED BY
JASLEEN KAUR
MBA Student — Development & Sustainable Finance

This project demonstrates how Central Bank Digital Currencies can revolutionize cross-border payments — reducing settlement from 3-5 days to seconds, ensuring real-time regulatory visibility, and providing atomic settlement guarantees. Built to showcase the future of international trade infrastructure.

LINK OF THE PROJECT - https://bridge-zenith.lovable.app/
