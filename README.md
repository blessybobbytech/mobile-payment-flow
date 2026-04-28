# mobile-payment-flow
End-to-end mobile payment flow demonstrating user journey, system behaviour, and application logic across a banking use case.
## User Story
As a retail banking client, I want to send an instant payment from my mobile app so that I can transfer funds quickly and securely without visiting a branch.
## Acceptance Criteria
## Acceptance Criteria
- [ ] User can search and select a beneficiary by name or IBAN
- [ ] Amount input enforces a maximum limit of €5,000 per transaction
- [ ] User must review and confirm payment before execution
- [ ] System displays clear success or error feedback after submission
- [ ] A unique payment reference number is generated and displayed

## Assumptions & Constraints
- Regulatory cap: €5,000 per transaction
- Authentication: user is already authenticated (biometric/session active)
- Backend: payment executed via REST API integration with core banking system
  
## Screens
| # | Screen | Purpose |
|---|--------|---------|
| 1 | Dashboard | Account overview and quick action shortcuts |
| 2 | Select Beneficiary | Search by name or IBAN, view recent contacts |
| 3 | Enter Amount | Input amount, select account, add note |
| 4 | Confirm Payment | Review transaction details before execution |
| 5 | Success | Display confirmation and reference number |

## Figma Prototype
[View interactive prototype here] https://www.figma.com/proto/ocAvqX565usQZj5gWAoES5/Instant-Payment-flow?node-id=4-30&t=RHg83TCWoKTH1rSp-1

## Tools Used
- Figma — wireframing & interactive prototype
- GitHub — project documentation

## Methodology
## Methodology
This solution is designed following Agile principles, with requirements defined as user stories and acceptance criteria. The approach reflects a cross-functional workflow involving analysis, design, and validation.
