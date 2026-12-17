# AutoLoc — JPA Fetch & Cascade Strategy

## 1. Fetch Strategy (`FetchType.LAZY` Everywhere)
All associations across the AutoLoc domain model (`@ManyToOne`, `@OneToMany`, `@OneToOne`, and `@ManyToMany`) are explicitly configured with **`FetchType.LAZY`**:

* **Preventing Cascading Query Chains:** By default, JPA sets `@ManyToOne` and `@OneToOne` to `FetchType.EAGER`. Left unchanged, loading a single `Paiement` would eagerly fetch its `Contrat`, which would fetch its `Reservation`, `Client`, `Vehicule`, and `Agence` in a single chain of joins or N+1 queries.
* **On-Demand Data Loading:** With `FetchType.LAZY`, Hibernate only queries related entities or collections when their getter is explicitly accessed within an active persistence context, keeping standard read queries fast and lightweight.
* **Collection Types (`Set` vs. `List`):** The `@ManyToMany` relationship between `Vehicule` and `Equipement` uses `Set` rather than `List` to avoid duplicate join rows and prevent Hibernate's `MultipleBagFetchException` if multiple collections are ever fetched together.

---

## 2. Cascade Strategy Justification

| Association | Cascade Rule | Architectural Justification |
| :--- | :--- | :--- |
| **`Contrat` → `Paiement`** (`@OneToMany`) | `CascadeType.ALL` | Payments are strictly dependent child records of a contract. Persisting, updating, or deleting a contract automatically propagates to its associated payments. |
| **`Reservation` → `Contrat`** (`@OneToOne`) | `CascadeType.ALL` | A rental contract cannot exist independently of its reservation. Lifecycle operations on a reservation propagate directly to its contract. |
| **`Client` → `Reservation`** (`@OneToMany`) | `CascadeType.PERSIST` | Saving a new client alongside initial reservations cascades the insert, while deleting a client does **not** silently wipe historical reservation records needed for accounting and audit trails. |
| **`Vehicule` → `Maintenance`** (`@OneToMany`) | `CascadeType.PERSIST` | Scheduling maintenance when saving a vehicle cascades the insert, while vehicle removal does **not** erase historical maintenance logs. |
| **`Agence` → `Vehicule`** (`@OneToMany`) | *None* | Vehicles are independent assets. Closing or deleting a branch agency must not delete its fleet from the system (vehicles can be reassigned). |
| **`Agence` → `Employe`** (`@OneToMany`) | *None* | Employees are independent domain entities that can be transferred between agencies without losing their records. |
| **`Reservation` → `Vehicule`** (`@ManyToOne`) | *None* | Unidirectional reference from reservation to vehicle; modifying a reservation must never cascade changes or deletions to the vehicle itself. |
| **`Vehicule` ↔ `Equipement`** (`@ManyToMany`) | *None* | Equipment items (e.g., GPS, baby seat) are shared catalog entries across many vehicles. Removing a vehicle must never delete shared equipment definitions. |
