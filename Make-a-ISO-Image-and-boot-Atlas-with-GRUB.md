# Requirements
- xorriso

# Process

An ISO Image of Atlas can be simply made by running ./mkiso.sh script that can be found in `atlas/src/`
It's recommended to use Ventoy to boot Atlas since is GRUB based.

When you boot the image in Ventoy, the GRUB menu entry displays showing the option to boot Atlas or the EFI Shell efi application for troubleshooting.

> [!NOTE]
> EFI Shell will not work on MacEFI for some reason

# Known issues
- Atlas will not boot when using GRUB
