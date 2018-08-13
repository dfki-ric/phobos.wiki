# Workflow

* auto-gen TOC:
{:toc}

## URDF editing
### Prerequisites
- have a URDF file and its required meshes (all in the same format)
- *newfolder* Phobos style folder with all required meshes copied to meshes/*meshtype*

### Workflow
- import the URDF file
- make your edits (like scaling a link and all its visuals, collisions alike)
- select the export folder: *newfolder*
- check the URDF export (**not** the mesh type checkboxes)
- select proper mesh linking (the mesh format of your meshes)
- export everything

### Result
- the changes are applied only to the URDF file
- meshes are linked to those provided in the *newfolder*
- mesh files are **not** overwritten and therefore not changed
