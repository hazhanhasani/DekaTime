# Database

The initial local store is proposed to be SQLite on the branch gateway. The final schema and synchronization strategy are pending design review.

Data-model requirements:
- employees and roles;
- enrolled devices and revocation state;
- raw observed network events;
- normalized attendance events;
- attendance sessions / daily summaries;
- correction requests and immutable audit entries;
- gateway health and synchronization checkpoints.

Keep raw observations separate from derived attendance decisions. This allows the event processor to be improved without losing the original evidence.

Never commit a live database or real employee records. Use synthetic fixtures only.
