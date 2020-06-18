# Material

## Description
Material contains texture and color data and can be put on objects to change their appearance

## Variables
`readonly string Name` Material Name

`readonly int MaterialType` Material Type. 1 - [Structure Material](https://github.com/justvova34/PhysBox/wiki/StructureMaterial), 0 - Default Material

## Functions

`SetTexture(Texture texture)` Sets Material Texture

`SetOcclusion(Texture texture)` Sets Material Occlusion map

`SetNormal(Texture texture)` Sets Material Normal map

`SetColor(Color color)` Sets Material [Color](https://github.com/justvova34/PhysBox/wiki/Color)