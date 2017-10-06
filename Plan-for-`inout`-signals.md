# Plan
- Add `data Inout (domain :: Domain) a` to [`clash-prelude:Clash.Signal.Internal`](https://github.com/clash-lang/clash-prelude/blob/master/src/Clash/Signal/Internal.hs), probably needs the `EmptyDataDecls` language extension
- Extend [ghcTypeToHWType](https://github.com/clash-lang/clash-compiler/blob/b78b260b3fe19f7d1f82c36e6619f500fb92f444/clash-ghc/src-ghc/Clash/GHC/NetlistTypes.hs#L33) so that `Inout domain a` is translated just like `a`.
- Extend the inputs and outputs to indicate whether it is an `Inout` in the [Component](https://github.com/clash-lang/clash-compiler/blob/b78b260b3fe19f7d1f82c36e6619f500fb92f444/clash-lib/src/Clash/Netlist/Types.hs#L76-L83) type.
- Add `isInoutType` to [`clash-lib:Clash.Netlist.Util`](https://github.com/clash-lang/clash-compiler/blob/b78b260b3fe19f7d1f82c36e6619f500fb92f444/clash-lib/src/Clash/Netlist/Util.hs) that checks whether a [`Type`](https://github.com/clash-lang/clash-compiler/blob/698a2a1f0c4f4dfe29f7e66116cc0a56ea475938/clash-lib/src/Clash/Core/Type.hs#L84) is an `Inout` type.
- In [`genComponentT`](https://github.com/clash-lang/clash-compiler/blob/b78b260b3fe19f7d1f82c36e6619f500fb92f444/clash-lib/src/Clash/Netlist.hs#L160) ensure that `Component` get a proper `inout` annotation.
- Extend the modules in `clash-lib:Clash.Backend` so that `inout` ports are created when the annotation in `Component` says so.

# Test
Build a primitive that uses `inout` ports, like an SDRAM controller, and test that proper HDL is generated.