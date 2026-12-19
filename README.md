# MiBand 9 Pro Scientific Calculator

A scientific calculator app project for Xiaomi Smart Band 9 Pro.

## Development status

The project is being developed with the goal of producing a Vela Quick App package (RPK) for the target device.

Target device: Xiaomi Smart Band 9 Pro  
Target firmware reported by the user: OS 3.1.190

## Planned features

- Basic arithmetic and parentheses
- Powers and roots
- Trigonometric functions
- Logarithms
- Constants such as pi and e
- Previous-answer memory

## Important

A successful source commit or CI build does not by itself prove that the app can be installed on the watch. Device compatibility and installation must be verified on the actual device.


## Source layout

- `app/src/manifest.json`: Vela Quick App manifest
- `app/src/pages/index/index.ux`: calculator screen and expression parser
- `.github/workflows/build.yml`: GitHub Actions build workflow

The first automated build is pending verification. The RPK package has not yet been confirmed.
