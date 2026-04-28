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
  2.2 We then process each item into a `HierarchyItem` using the records.  
3. The resulting list of HierarchyItems are passed to the hierarchy root for rendering.

# Hierarchy Item Metadata

# Search

# Canvas Functions

# Item Placement
