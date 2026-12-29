# Security

## Pillow ImageMath

The Windows 1.5.1 packages exclude PIL.ImageMath and PIL._imagingmath. The build checks both application manifests before allowing the scoped CVE-2026-137940 exception. Source environments with Pillow 13.0.0 still contain that module. Do not evaluate untrusted expressions. Remove the exception when updating to a fixed Pillow release.
