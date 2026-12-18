# Vehicle handover photo check

Flag possible new damage for a person to review against pickup and return photos.

**Status** · Project brief. Implementation and benchmark results are pending.

## Problem

Pickup and return inspections can lead to disputes over when damage appeared.

## Proposed implementation

Capture comparable views at pickup and return. A vision model describes and compares damage, then flags possible changes alongside the source images for human review.

## Evaluation plan

Label 30 pickup and return photo pairs. Report the missed-damage rate separately from false alerts and include variation in lighting and viewpoint.

## Stretch goal

Extract expense records from fuel receipt photos.
