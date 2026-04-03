# Advisory Council of AI Agents - Platform Planning

## Vision

Une plateforme de **conseil d'agents IA spécialisés Web3** qui collaborent pour conseiller et exécuter des stratégies DeFi, avec sécurité hardware (Ledger) et contrôle mobile (WalletConnect). Les agents proposent, l'humain signe, Ledger enforce.

---

## 1. Recherche & Contexte Technique

### 1.1 Repo de Base : `ledger-agent-intents`

Le repo [brackets-fistfulayen/ledger-agent-intents](https://github.com/brackets-fistfulayen/ledger-agent-intents) fournit une base solide :

| Composant | Détail |
|-----------|--------|
| **Monorepo** | pnpm workspaces + Turborepo |
| **Stack** | TypeScript, Vite + React (frontend), Express (backend) |
| **Ledger** | Connect Kit + wagmi connector, DMK integration |
| **Smart Contracts** | SpendingVault (Solidity) - beacon proxy upgradeable, limites par tx et daily rolling |
| **Intent System** | State machine : pending → signed → broadcasting → confirmed/failed |
| **Auth Agent** | secp256k1 keypairs, rate limiting (10/min/agent), TTL 24h |
| **x402** | Pay-per-call API access avec micro-paiements signés hardware |
| **EIP-712** | Cosigned spending via SpendApproval struct |

**Architecture existante :**
- `packages/shared` - Types, state machine, configs chains (Base, Sepolia)
- `packages/skill` - CLI skill pour agents (OpenClaw)
- `packages/ledger-button-core` - Logique Ledger partagée
- `apps/web` - React UI pour review/sign intents
- `apps/backend` - Express API (dev) / Vercel serverless (prod)

### 1.2 Ledger Clear Signing (ERC-7730)

**Qu'est-ce que c'est ?** Un standard qui permet aux hardware wallets d'afficher des détails lisibles au lieu de hex brut. Trois composants :
1. **JSON Descriptors** - Métadonnées de parsing/affichage par contrat
2. **Generic Parser** - Firmware Ledger qui lit les descriptors
3. **Registry** - Repo GitHub curé avec tous les descriptors validés

**44 protocoles déjà enregistrés**, dont les majeurs DeFi :

| Catégorie | Protocoles |
|-----------|-----------|
| **DEX / Aggregators** | Uniswap (7 fichiers), 1inch (12 fichiers), ParaSwap, LI.FI, QuickSwap, DeGate |
| **Lending** | Aave (V2, V3), Morpho (107 fichiers !), MakerDAO |
| **Liquid Staking** | Lido, Swell, Kiln (32 fichiers), P2P, Figment, BenQi |
| **Yield** | Ethena (USDe/sUSDe), Lombard, Fellow Fund |
| **Bridges** | LI.FI, StarkGate |
| **Stablecoins** | Circle (USDC), Tether |
| **Multisig** | Safe (25 fichiers) |
| **Standards** | ERC-20, ERC-721, ERC-4626 |

### 1.3 WalletConnect

**Agent SDK** (`@walletconnect/cli-sdk`) - exactement conçu pour notre use case :
- Wallet connection via QR code ou programmatique
- Message signing (personal + EIP-712)
- Transaction execution (EVM + Solana)
- Cross-chain bridging via LI.FI
- Mode automated pour agents autonomes

**Flow :**
1. Agent génère un pairing URI
2. Mobile wallet scanne/deep link
3. Session établie (namespaces CAIP-2)
4. Agent envoie signing request via relay
5. User approuve sur mobile → signature relayée
6. Agent reçoit la tx signée

**Limitations :**
- User doit être online pour approuver
- Sessions expirent après 7 jours
- Project ID requis (Reown Cloud)
- SDK en beta (v0.1.x)
- Latence relay : 1-3 secondes

---

## 2. Pourquoi Polymarket est Mort pour le Clear Signing

Polymarket utilise des mécanismes de trading spécifiques (CLOB, CTF Exchange) qui **ne sont pas dans le registry ERC-7730**. Implémenter le clear signing pour Polymarket nécessiterait :
- Écrire des descriptors ERC-7730 custom pour tous leurs contrats
- Les faire valider et merger dans le registry Ledger
- Trop de travail pour un hackathon, et pas de garantie d'acceptation

**Solution : pivoter vers des protocoles qui ont DÉJÀ le clear signing.**

---

## 3. Idées Alternatives - "Next Dimension"

### IDÉE A : "DeFi Advisory Council" - Yield Optimization Multi-Protocol (RECOMMANDÉE)

**Concept :** Un conseil de 4-5 agents spécialisés qui débattent et proposent des stratégies de yield optimization à travers les protocoles DeFi supportés par le clear signing.

**Les Agents du Conseil :**

| Agent | Spécialité | Protocoles | Rôle |
|-------|-----------|-----------|------|
| **StakeAdvisor** | Liquid Staking | Lido, Swell | Analyse des rendements staking, timing optimal |
| **LendingAdvisor** | Lending/Borrowing | Aave, Morpho (107 vaults !) | Comparaison taux, gestion collatéral, health factors |
| **SwapAdvisor** | Trading/Swaps | Uniswap, 1inch, ParaSwap | Routing optimal, timing de marché, slippage |
| **YieldAdvisor** | Yield Farming | Ethena, Kiln, Morpho Vaults | Stratégies de rendement, comparaison de vaults |
| **RiskManager** | Risk Assessment | Tous | Évalue le risque global, propose des limites, vote contre si trop risqué |

**Flow Utilisateur :**
1. User donne une direction ("Je veux maximiser le yield sur 10 ETH avec un risque modéré")
2. Les agents délibèrent entre eux (on voit le débat en live)
3. Ils proposent un plan multi-step (ex: stake 5 ETH sur Lido → supply 5 stETH sur Morpho → swap rewards en USDC sur 1inch)
4. **Clear signing sur CHAQUE étape** - l'utilisateur voit exactement ce que chaque tx fait sur son Ledger
5. Validation mobile via WalletConnect si dans les limites, sinon signature Ledger requise

**Pourquoi c'est "next dimension" :**
- Multi-agent deliberation visible (pas juste un agent qui décide)
- Clear signing natif sur TOUS les protocoles utilisés
- Gestion de portefeuille DeFi complète et automatisée
- Le SpendingVault du repo de base gère les limites (auto-execute si < seuil, sinon signature requise)

---

### IDÉE B : "DeFi Safe Guard" - Smart Account avec Conseil d'Agents

**Concept :** Utiliser Safe (Gnosis Safe, 25 fichiers dans le registry !) comme smart account, et les agents comme "signataires virtuels" d'un multisig.

**Architecture :**
- Safe smart account = le "vault" du portefeuille
- Agents = proposeurs de transactions
- User = signataire final via Ledger
- Seuils configurables : si < 100$, auto-execute ; si > 100$, 2/3 agents doivent être d'accord + signature user

**Avantage unique :** Le multisig Safe a le clear signing complet. Chaque tx du Safe est lisible sur le Ledger.

---

### IDÉE C : "Cross-Chain DeFi Navigator"

**Concept :** Les agents spécialisés par chaîne (Ethereum, Base, Polygon) utilisent LI.FI pour le bridging et optimisent les stratégies cross-chain.

**Scénario :** "Déplace mes assets vers la chaîne avec les meilleurs yields" → Les agents analysent les taux sur chaque chaîne, proposent un bridge + deploy optimisé.

---

### IDÉE D : "Agent-Powered DCA & Portfolio Rebalancing"

**Concept :** Configuration de stratégies récurrentes (DCA, rebalancing) que les agents exécutent automatiquement dans les limites du SpendingVault.

**Scénario :** "DCA 500$ en ETH chaque semaine via Uniswap" → L'agent swap automatiquement si dans la daily limit, sinon push notification mobile pour approval.

---

## 4. Recommandation : Combinaison A + D

**L'idée gagnante pour le hackathon** combine :
- **Conseil d'agents** (Idée A) pour l'aspect impressionnant et démonstratif
- **Auto-execution dans les limites** (Idée D) pour montrer le SpendingVault en action
- **Clear signing** sur des protocoles réels (Uniswap, Aave, Lido, Morpho)
- **Mobile control** via WalletConnect pour l'approval flow

---

## 5. Architecture Technique Proposée

```
┌─────────────────────────────────────────────────────┐
│                    MOBILE APP                        │
│  (React Native + WalletConnect AppKit)               │
│  - Dashboard portfolio                               │
│  - Visualisation débat agents                        │
│  - Approval/Reject transactions                      │
│  - Configuration directions investissement           │
│  - Push notifications signing requests               │
└──────────────────────┬──────────────────────────────┘
                       │ WalletConnect Relay
                       │ (Agent SDK)
┌──────────────────────▼──────────────────────────────┐
│                   BACKEND                            │
│  (Express/Vercel - TypeScript)                       │
│                                                      │
│  ┌─────────────────────────────────────────────┐     │
│  │         AGENT ADVISORY COUNCIL              │     │
│  │                                             │     │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐    │     │
│  │  │  Stake   │ │ Lending  │ │   Swap   │    │     │
│  │  │ Advisor  │ │ Advisor  │ │ Advisor  │    │     │
│  │  └────┬─────┘ └────┬─────┘ └────┬─────┘    │     │
│  │       │             │            │          │     │
│  │  ┌────▼─────┐ ┌─────▼────┐                  │     │
│  │  │  Yield   │ │   Risk   │                  │     │
│  │  │ Advisor  │ │ Manager  │                  │     │
│  │  └──────────┘ └──────────┘                  │     │
│  │                                             │     │
│  │  → Deliberation Engine (debate & vote)      │     │
│  │  → Intent Generator (structured intents)    │     │
│  └─────────────────────────────────────────────┘     │
│                                                      │
│  ┌─────────────────────────────────────────────┐     │
│  │         INTENT PIPELINE                     │     │
│  │  pending → approved → signed → broadcast    │     │
│  │  → confirmed / failed                       │     │
│  └─────────────────────────────────────────────┘     │
│                                                      │
│  ┌─────────────────────────────────────────────┐     │
│  │      SPENDING VAULT CONTROLLER              │     │
│  │  - Check limits (per-tx, daily rolling)     │     │
│  │  - Auto-execute if within limits            │     │
│  │  - Request signature if exceeds limits      │     │
│  └─────────────────────────────────────────────┘     │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│               ON-CHAIN (Base / Ethereum)             │
│                                                      │
│  ┌──────────────┐  ┌──────────────┐                  │
│  │ SpendingVault│  │  ERC-7730    │                  │
│  │ (per user)   │  │ Clear Signing│                  │
│  └──────┬───────┘  └──────────────┘                  │
│         │                                            │
│  ┌──────▼──────────────────────────────────────┐     │
│  │  DeFi Protocols                             │     │
│  │  Uniswap │ Aave │ Lido │ Morpho │ 1inch    │     │
│  └─────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────┘
```

---

## 6. Stack Technique Détaillée

| Layer | Technologie | Justification |
|-------|-------------|---------------|
| **Mobile** | React Native + Expo | Cross-platform, WalletConnect AppKit RN disponible |
| **Mobile Wallet** | `@reown/appkit-wallet-react-native` | SDK officiel pour recevoir signing requests |
| **Backend** | Express + TypeScript (from base repo) | Déjà en place dans le repo de base |
| **Agents IA** | Claude API (Anthropic SDK) | Agents spécialisés avec system prompts différents |
| **Deliberation** | Custom engine (round-robin debate) | Chaque agent analyse, propose, vote |
| **Blockchain** | wagmi + viem | Déjà utilisé dans le repo de base |
| **Clear Signing** | ERC-7730 via Ledger Connect Kit | Natif dans le repo de base |
| **Smart Contracts** | SpendingVault (from base repo) | Limites de dépense, cosigned spending |
| **WalletConnect** | `@walletconnect/cli-sdk` | Agent-to-wallet relay |
| **Data Feeds** | DeFi Llama API, on-chain reads | Yields, TVL, taux en temps réel |
| **Database** | Neon PostgreSQL (from base repo) | Déjà configuré pour Vercel |

---

## 7. Évaluation de la Charge de Travail

### Ce qu'on récupère du repo de base (GRATUIT)
- [x] Monorepo setup (pnpm, Turborepo, Biome, Vitest)
- [x] Ledger Connect Kit integration
- [x] SpendingVault smart contracts + VaultFactory
- [x] Intent state machine + API
- [x] Agent auth (secp256k1)
- [x] React frontend skeleton
- [x] Express backend skeleton
- [x] EIP-712 cosigned spending
- [x] wagmi/viem blockchain integration

### Ce qu'on doit construire

#### Phase 1 : Core Advisory Council (Jour 1 - ~8-10h)

| Tâche | Estimation | Complexité |
|-------|-----------|-----------|
| Setup agents IA avec Claude API (5 agents, system prompts) | 2-3h | Moyenne |
| Deliberation engine (debate loop, voting, consensus) | 3-4h | Haute |
| Intent generator (transformer décisions agents → intents structurés) | 2-3h | Moyenne |
| Intégration data feeds DeFi (DeFi Llama, on-chain reads) | 1-2h | Basse |

#### Phase 2 : DeFi Protocol Integration (Jour 1-2 - ~6-8h)

| Tâche | Estimation | Complexité |
|-------|-----------|-----------|
| Adapter le SpendingVault pour multi-protocol (Uniswap, Aave, Lido) | 3-4h | Haute |
| Routing transactions vers les bons protocoles | 2-3h | Moyenne |
| Tests avec clear signing sur testnet | 1-2h | Basse |

#### Phase 3 : Mobile App (Jour 2 - ~8-10h)

| Tâche | Estimation | Complexité |
|-------|-----------|-----------|
| Setup React Native + Expo | 1h | Basse |
| WalletConnect integration (AppKit) | 2-3h | Moyenne |
| Dashboard portfolio (vue des positions) | 2-3h | Moyenne |
| Visualisation débat agents (chat-like UI) | 2-3h | Moyenne |
| Approval flow (approve/reject avec WalletConnect) | 1-2h | Moyenne |

#### Phase 4 : Polish & Demo (Jour 2-3 - ~4-6h)

| Tâche | Estimation | Complexité |
|-------|-----------|-----------|
| End-to-end flow testing | 2-3h | Haute |
| Demo scenario préparation | 1-2h | Basse |
| UI polish + edge cases | 1-2h | Moyenne |

### Total Estimé : ~26-34h de dev

### Équipe Recommandée : 3-4 devs

| Rôle | Focus |
|------|-------|
| **Dev 1** | Backend + Agents IA + Deliberation Engine |
| **Dev 2** | Smart Contracts + DeFi Protocol Integration |
| **Dev 3** | Mobile App (React Native + WalletConnect) |
| **Dev 4** (optionnel) | Frontend Web + Clear Signing + Tests |

---

## 8. Risques et Points de Vigilance

| Risque | Impact | Mitigation |
|--------|--------|-----------|
| WalletConnect Agent SDK en beta | Moyen | Fallback sur Sign Client bas niveau |
| Clear signing pas dispo sur testnet pour certains protocoles | Haut | Tester d'abord sur les protocoles les mieux supportés (Uniswap, Lido) |
| Temps de deliberation agents trop long | Moyen | Limiter à 2-3 rounds de débat, timeout |
| Complexité multi-protocol | Haut | Commencer par 2 protocoles (Uniswap + Lido), ajouter les autres si temps |
| React Native + WalletConnect setup time | Moyen | Utiliser les exemples officiels Reown |
| Coûts API Claude pour agents multiples | Bas | Utiliser Haiku pour les délibérations, Sonnet pour les décisions finales |

---

## 9. MVP pour le Hackathon (Scope Minimum)

Si le temps est serré, voici le **MVP absolu** :

1. **2 agents** (StakeAdvisor + SwapAdvisor) au lieu de 5
2. **2 protocoles** (Uniswap + Lido) au lieu de 5
3. **Web app seulement** (pas de mobile) avec WalletConnect pour la connexion Ledger
4. **Deliberation simplifiée** (1 round de débat, vote majoritaire)
5. **Clear signing demo** sur une seule transaction type

**Temps MVP : ~12-16h** (faisable en solo sur 2 jours)

---

## 10. Points Différenciants pour les Juges

1. **Multi-agent visible** : Le débat entre agents est transparent, pas une black box
2. **Clear signing natif** : Sécurité hardware sur CHAQUE transaction DeFi
3. **Spending limits** : Auto-execution intelligente (smart automation, pas blind automation)
4. **Mobile-first approval** : UX moderne, contrôle depuis le téléphone
5. **Protocoles réels** : Pas un mock, vrais protocoles DeFi avec clear signing validé par Ledger
6. **Architecture extensible** : Ajouter un agent = ajouter un expert au conseil
