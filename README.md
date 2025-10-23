# Music Festival Production

Smart contract designed for music festival production companies to coordinate vendor relationships, stage logistics, artist hospitality, and crowd management operations.

## Main Components

Festivals store core event details with organizer tracking and status progression. Vendors link to specific festivals with service types, contract amounts, and payment tracking - essential for managing the dozens of vendors typical festivals require. Stage management tracks capacity limits and equipment configurations per stage.

Artist hospitality captures rider requirements, arrival schedules, and set times with dedicated coordinators. This addresses the reality that large festivals juggle hundreds of artists across multiple stages with complex timing requirements.

## Practical Benefits

The festival-vendor composite key pattern means you can query all vendors for a specific festival efficiently, or look up a specific vendor's details. Payment status tracking helps production teams monitor vendor payments across the entire event. Artist scheduling with arrival times helps coordinate backstage logistics - knowing who needs to be where and when prevents bottlenecks.
