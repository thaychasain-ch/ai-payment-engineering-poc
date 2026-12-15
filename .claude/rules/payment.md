# Payment approval acceptance criteria

- Require a positive amount. Treat repeated identical requests with the same idempotency key as one payment.
- Only an authorized approver may approve a pending payment.
- Compare the authenticated actor ID to the stored creator ID. Reject self-approval even when the creator is an approver.
- Record a rejected attempt without changing payment status.
- Record the successful approver and prevent a second approval.
