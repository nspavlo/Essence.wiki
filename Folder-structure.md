# Folder structure for modules

Example for a "Rockets" module that can preset "List" and "Details".
```
Rockets
  / Details
    ...
  / List
    / View
      .RocketsContainerViewController
      .RocketsTableViewCell
      .RocketsTableViewController
    / ViewModel
      .RocketsListItemViewModel
      .RocketsListViewModel
  .RocketsFlowCoordinator
```

# Folder structure
Folder contents should be sorted by name by separating "Folders" and "Files":

**Preferred**:
```
 A
 D
 .B
 .C
```
**Not Preferred:**
```
 A
 .B
 .C
 D
```