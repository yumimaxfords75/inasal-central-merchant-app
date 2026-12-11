# Firestore data model proposal

Use one document per restaurant in `restaurants/{restaurantId}`. Each record below is a subcollection document under that restaurant. Include `createdAt`, `updatedAt`, and `createdBy` audit fields on all mutable records.

## Collections

- `users/{uid}`: `displayName`, `email`, `role` (`owner|manager|cashier|kitchen`), `active`, `createdAt`.
- `orders/{orderId}`: `orderNumber`, `channel` (`walk_in|grabfood|foodpanda`), `externalReference`, `status` (`pending|preparing|ready|completed|cancelled`), `items[]` (`menuItemId`, `nameSnapshot`, `qty`, `unitPrice`, `lineTotal`), `subtotal`, `discount`, `total`, `orderDate`, `createdBy`.
- `menuItems/{itemId}`: `name`, `category`, `description`, `price`, `available`, `recipeId`, `createdAt`, `updatedAt`.
- `inventory/{inventoryItemId}`: `name`, `quantity`, `unit`, `reorderLevel`, `unitCost`, `updatedAt`.
- `inventoryMovements/{movementId}`: `inventoryItemId`, `type` (`purchase|usage|adjustment|waste`), `quantity`, `unitCost`, `reference`, `createdAt`, `createdBy`.
- `expenses/{expenseId}`: `category`, `description`, `amount`, `expenseDate`, `receiptUrl`, `createdBy`.
- `recipes/{recipeId}`: `menuItemId`, `yield`, `ingredients[]` (`inventoryItemId`, `quantity`, `unit`), `computedCost`.
- `auditLogs/{logId}`: `actorUid`, `action`, `entityType`, `entityId`, `timestamp`, `metadata`.

## Security rules principles

- Require Firebase Authentication for every read/write.
- Verify the user's `active` flag and role from `restaurants/{restaurantId}/users/{uid}`.
- Only owner can invite/deactivate users and change roles or restaurant settings.
- Cashier can create orders and update allowed order statuses, but cannot read expenses/payroll or edit inventory cost.
- Kitchen role can read order tickets and update preparation status only.
- Validate numeric values, allowed status transitions, and restaurant ownership server-side.
- Use Cloud Functions for privileged role assignment, order number generation, stock deduction, and audit logging.

Do not deploy permissive rules such as `allow read, write: if true`.
