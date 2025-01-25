In an upcoming version, all Terrain Generation will be completely Lua driven, allowing for fully customizable world generation.
BetrockServer exposes the following functions to use with World Generation:
* tba

The one function any world generation script MUST provide is **GenerateBlock**, which expects x,y,z and how many blocks it's been since the sky was visible.