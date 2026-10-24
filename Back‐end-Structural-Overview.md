# Back-end Internal Structure
```mermaid
block
    columns 3
    in(("Input")) vfx(("VFX")) sfx(("SFX"))

    block:g:3
        columns 3
        comm["Communication Layer"]:3

        a1<["Input"]>(down)
        a2<["Events"]>(up)
        a3<["Motion"]>(up)

        logic("Game Logic"):2
        interp("Interpolator"])

        a4<["Collision"]>(y)
        a5<["Network"]>(y)
        space

        phys["Physics Engine"]
        sync["Synchronizer"]

        logic --> interp
    end

    in --> comm
    comm --> vfx
    comm --> sfx
```