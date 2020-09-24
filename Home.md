Usage:

`{ }:`

`let`
  `sources = import ./nix/sources.nix;`
  `pkgs = import sources.nixpkgs { overlays= [ (import ../neovim-conf/neovim-overlay.nix) ]; };`

  `gitignore = pkgs.nix-gitignore.gitignoreSourcePure [ ./.gitignore ];`

  `myHaskellPackages = pkgs.haskellPackages.override {`
    `overrides = hself: hsuper: {`
      `"ananlang" =`
        `hself.callCabal2nix`
          `"ananlang"`
          `(gitignore ./.)`
          `{};`
    `};`
  `};`

  `shell = myHaskellPackages.shellFor {`
    `name = "anl-shell";`
    `packages = p: [`
      `p."ananlang"`
    `];`
    `buildInputs = [`
      `pkgs.haskellPackages.cabal-install`
      `pkgs.haskellPackages.ghcid`
      `pkgs.haskellPackages.ormolu`
      `pkgs.haskellPackages.hlint`
      `pkgs.haskellPackages.ghcide`
      `pkgs.neovim`
      `pkgs.niv`
      `pkgs.nixpkgs-fmt`
    `];`
    `withHoogle = true;`
    `shellHook = ''`
      `alias nvim="nvim -u ~/projects/neovim-conf/init.vim"`
    `'';`
  `};`

  `exe = pkgs.haskell.lib.justStaticExecutables (myHaskellPackages."ananlang");`

  `docker = pkgs.dockerTools.buildImage {`
    `name = "ananlang";`
    `config.Cmd = [ "${exe}/bin/ananlang" ];`
  `};`
`in`
`{`
  `inherit shell;`
  `inherit exe;`
  `inherit docker;`
  `inherit myHaskellPackages;`
  `"ananlang" = myHaskellPackages."ananlang";`
`}`
