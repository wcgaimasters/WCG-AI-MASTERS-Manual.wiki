### 1. Compilation Error - 'relocation R_X86_64_32 against ...'

This error can happen when your PC setting is not compatible with [our precompiled external libraries](https://github.com/wcgaimasters/wcg_ai_soccer/tree/master/extlibs).

To resolve this issue, **Boost** and **Bonefish** libraries need to be compiled on your PC.

**Boost**

First, delete the incompatible boost on `wcg_ai_soccer/extlibs/boost-1.65.1`.

- If your OS supports **apt**, you can install boost on your PC with `apt install libboost1.65-all-dev`.
- If your OS does not support **apt**, you can install [boost 1.65.1](https://www.boost.org/users/history/version_1_65_1.html) on your PC following [the boost official documentation](https://www.boost.org/doc/libs/1_70_0/more/getting_started/unix-variants.html#prepare-to-use-a-boost-library-binary).


**Bonefish**

1. Clone [the Bonefish source](https://github.com/tplgy/bonefish) using `git clone --recursive https://github.com/tplgy/bonefish.git`.
2. Go to the bonefish root directory and execute following commands

`mkdir build && cd build`

`cmake ..`

`make -j8`

`cd src`

3. From the `build/src` directory, copy `libbonefish.a` into `wcg_ai_soccer/extlibs/bonefish/lib/linux`, replacing the incompatible library file.