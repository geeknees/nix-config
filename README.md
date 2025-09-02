```sh
sudo nixos-rebuild switch --flake .#myNixOS
```

```sh
sudo nix-env --delete-generations +1 -p /nix/var/nix/profiles/system
sudo nixos-rebuild boot  --flake .#myNixOS
```
