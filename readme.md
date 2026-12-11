# conda packages

release some packages to conda ecosystem

you can find packages at this channel:

- <https://prefix.dev/channels/trim21-pkg>

## install

packages are also mirrored to an OCI channel on GitHub Container Registry, which pixi can consume directly:

```shell
pixi global install <package> --channel oci://ghcr.io/trim21/personal-feedstock/trim21-pkgs
```

or add it to a project:

```shell
pixi add <package> --channel oci://ghcr.io/trim21/personal-feedstock/trim21-pkgs
```

## packages

|   package    | version  | build |
| :----------: | :------: | :---: |
|    clice     |  1.2.0   |   1   |
|    lfs-s3    |  0.3.0   |   0   |
|    mihomo    | 1.19.34  |   2   |
|   promtool   |  3.17.0  |   0   |
| rust-glancer |  0.5.3   |   0   |
|    xclang    | 23.1.7.1 |   0   |
