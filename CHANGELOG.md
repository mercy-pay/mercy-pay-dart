# Journal des changements

## 0.3.0 (9 décembre 2026)

- Nouveau moyen de paiement `'mercy_wallet'` : sur `payments.create()`, les devis de frais et les sessions de paiement (`payment_method_types`, `preferred_payment_method`). Le client valide dans son application Mercy Wallet, sans frais pour lui.
- `next_action.type` peut valoir `wallet_approval`, avec `approval_url` (à ouvrir sur le téléphone ou à montrer en QR code) et `expires_at` (15 minutes).
- Nouveau : `mercyPay.topUps` (recharger le solde d'un partenaire de transfert) et `mercyPay.payoutBatches` (jusqu'à 100 retraits en un appel).
- Nouveau : `client_reference`, `sender`, `recipient` et `purpose` sur les retraits, `to_provider` sur les virements entre soldes.
- Nouveau : `paymentLinks.duplicate()` et `paymentLinks.unarchive()` sur les liens de paiement.
- Nouveaux événements : `payout.created` et `payout.processing`.

## 0.2.0 (18 novembre 2026)

- La documentation de chaque méthode liste les paramètres que l'API accepte, et lesquels sont obligatoires.
- Nouveau : `embedDomains`, pour les sites autorisés du paiement intégré.
- Nouveau : `MercyPayCatalog` (pays, opérateurs, types d'événements).
- Nouveau : `payments.waitForFinalStatus()` et `checkoutSessions.waitForCompletion()`.
- Nouveau : `testHelpers.mobileMoneyNumbers()` et `testHelpers.mobileMoneyNumber()`.

## 0.1.0 (16 novembre 2026)

- Première version : client, 70 opérations, pagination, erreurs typées, nouvelles tentatives et webhooks.
