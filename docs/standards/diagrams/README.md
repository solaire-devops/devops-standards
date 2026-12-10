# Diagrams

Diagrams embedded in the standards. Each one has two files:

| File | Purpose |
| --- | --- |
| `<name>.svg` | The source. Edit this file |
| `<name>.png` | The image embedded in the standards and copied to Confluence. Export it from the SVG after every edit |

| Diagram | Used in |
| --- | --- |
| [change-management-process](./change-management-process.svg) | [change-management.md](../change-management.md#process-at-a-glance) |
| [production-access-routes](./production-access-routes.svg) | [cloud-access.md](../cloud-access.md#routes-into-production) |
| [ci-cd-pipeline](./ci-cd-pipeline.svg) | [ci-cd.md](../ci-cd.md#from-pull-request-to-production) |
| [branching-model](./branching-model.svg) | [version-control.md](../version-control.md#branching-model) |
| [vulnerability-management-process](./vulnerability-management-process.svg) | [vulnerability-management.md](../vulnerability-management.md#process-at-a-glance) |

## Updating a diagram

1. Change the standard's text first. A diagram summarizes a standard and never adds a rule of its own.
2. Edit the SVG in a text editor or a vector editor such as Inkscape. Keep the existing colours: blue for normal, red for emergency, green for standard, amber for decisions and on-request access.
3. Export the PNG at twice the SVG's size, for example with headless Chrome, where `WIDTH` and `HEIGHT` are the `width` and `height` in the SVG's first line:

   ```
   chrome --headless=new --hide-scrollbars --force-device-scale-factor=2 --window-size=WIDTH,HEIGHT --screenshot=<name>.png <name>.svg
   ```

4. Commit the SVG and the PNG in the same pull request as the text change.
