See `src/utils`.

# Hierarchy and Record Builders
Miro Board Items are fetched as a list but we need to transform them into a tree model to render the hierarchy.
The following records index often referenced items in the list for optimized processing:

1. Item Record
2. Connection Record
3. Tag Record

<img width="1013" height="566" alt="image" src="https://github.com/user-attachments/assets/5991ae24-7a7d-4c2e-82b8-33387ca1d463" />

## Steps
1. We fetch board items from the Miro Web SDK.
2. We transform the list of items into `HierarchyItem` tree models.  
  2.1 To optimize transforming the list into a tree structure, we build records to index commonly referenced entities.  
  2.2 We then process each item into a `HierarchyItem` model using the records.  
3. The resulting list of `HierarchyItem` models  are passed to the hierarchy root for rendering.

# Hierarchy Item Metadata
Some visual cues we wanted to expose that BLV users might find useful are related to a topic's tree density: how many sub-topics it contains and how deep a sub-topic goes. Since screenreader navigation can employ breadth or depth-first traversal of the hierarchy, we believe this information will help BLV users anticipate the time and effort needed to explore the topic.

<img width="798" height="501" alt="image" src="https://github.com/user-attachments/assets/0668f926-e47d-40b9-be1b-8f3a7e1cb59e" />

## Metadata
We currently have the following metadata:
1. total sub-topics - number of descendant items from Sticky Note tree
2. levels deep - highest number of levels between the Sticky Note and deepest descendant

# Search

# Canvas Functions

# Item Placement
