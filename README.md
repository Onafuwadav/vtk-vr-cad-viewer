<div align="center">

  <h1>VTK VR CAD Viewer</h1>

  <p>
    A desktop C++ viewer for a Formula Student car's CAD parts, with a virtual reality mode through SteamVR.
  </p>

<h4>
  <a href="https://onafuwadav.github.io/vtk-vr-cad-viewer/">Documentation</a>
</h4>
</div>

## About the Project

A desktop viewer for the CAD models of a Formula Student car, built as a group project at the University of Nottingham. It has two parts:
 
* **Desktop app:** Load STL parts or whole folder into a tree view in a Qt window rendered with VTK
* **VR mode:** View the assembly in a SteamVR headset, moving and rotating it with the controllers
<details>
  <summary>Features</summary>
- **STL loading**: Open single STL file or whole folder of parts at once
- **Tree view of model parts**: Custom `QAbstractItemModel` (`ModelPartList` / `ModelPart`) holds the assembly hierarchy
- **Part editing**: Options dialog to rename a part, change its colour and toggle its visibility or remove part from the scene
- **VTK filters**: Toggle shrink and clip filters you can toggle on parts
- **Scene lighting**
- **VR mode**: Start and stop VR session where scene is mirrored into an OpenVR renderer running on its own thread so the Qt interface stays responsive
- **VR controller bindings** for HTC Vive, Valve Index, Oculus Touch and HP Motion Controllers
- **Doxygen documentation** for all classes [hosted on GitHub Pages](https://onafuwadav.github.io/vtk-vr-cad-viewer/)
</details>

<details>
  <summary>Architecture</summary>
  
```mermaid
    flowchart LR
      subgraph D[Desktop mode - Qt + VTK]
        direction LR
        STL["STL files / folders"] --> T["Tree view"]
        T --> O["Option dialog<br/>name, colour, visibility"]
        T --> F["Shrink / clip filters"]
        T --> V["VTK render window"]
      end
      subgraph R[VR mode]
        direction LR
        RT["VR render thread"] --> H["SteamVR headset"]
        C[Controllers] --> RT
      end
      T -- "copies parts on VR start" --> RT
      D -- "rotate / stop commands" --> RT
```

```mermaid
flowchart TD
  subgraph D[Desktop app - Qt + VTK]
    STL["STL files / folders"] --> T["Tree view<br/>(ModelPartList)"]
    T --> O["Option dialog<br/>name, colour, visibility"]
    T --> F["Shrink / clip filters"]
    T --> V["VTK render window"]
  end
  subgraph R[VR mode - OpenVR]
    C["Controllers<br/>(4 headset bindings, 10 actions)"] --> RT["VR render thread<br/>(VRRenderThread)"]
    RT --> H["SteamVR headset"]
  end
  T -- "copies the parts when VR starts" --> RT
  D -- "rotate / stop commands" --> RT
  ```
</details>

### My Role
 
* **VR integration lead.** I extended the render thread that runs the OpenVR loop alongside the Qt window and wrote the controller bindings for the VR headsets
* **Desktop features.** I wrote STL file and folder import into the tree view, per-part colour changes and built the Windows installer.

### Tech Stack

[![C++][cpp-badge]][cpp-url] [![OpenVR][openvr-badge]][openvr-url] [![Doxygen][doxygen-badge]][doxygen-url] [![CMake][cmake-badge]][cmake-url] [![Qt][qt-badge]][qt-url] [![VTK][vtk-badge]][vtk-url] 

## Getting Started

### Prerequisites
- Qt 6 and CMake 3.16+
- VTK built from source with `VTK_GROUP_ENABLE_Qt` and `VTK_MODULE_ENABLE_VTK_RenderingOpenVR` turned on
- SteamVR and a headset only for VR mode

### Installation
```bash
git clone https://github.com/Onafuwadav/vtk-vr-cad-viewer.git
cd vtk-vr-cad-viewer/src
cmake -S . -B build -DCMAKE_PREFIX_PATH="<path-to-Qt>;<path-to-VTK>"
cmake --build build --config Release
```

## Usage

1. Open an STL file or a folder of STL parts from the toolbar.
2. Select a part in the tree and open **Item Options** to change its name, colour or visibility.
3. Toggle the **Shrink** or **Clip** filter on a part.
4. Click **Start VR** to view the model in your headset, and **Stop VR** to end the session.

Controller bindings are included for HTC Vive, Valve Index, Oculus Touch and HP Motion Controllers.

## Contact

David Onafuwa: [LinkedIn](https://www.linkedin.com/in/david-onafuwa) · [Donafuwa@outlook.com](mailto:Donafuwa@outlook.com)

## Acknowledgements

- `ModelPart`, `ModelPartList` and `VRRenderThread` started from module template code by P. Evans, University of Nottingham ([EEEE2076](https://github.com/plevans/EEEE2076))


<!-- Tech stack badges -->
[cpp-badge]: https://img.shields.io/badge/C%2B%2B17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white
[cpp-url]: https://isocpp.org/
[qt-badge]: https://img.shields.io/badge/Qt_6-41CD52?style=for-the-badge&logo=qt&logoColor=white
[qt-url]: https://www.qt.io/
[vtk-badge]: https://img.shields.io/badge/VTK-1F6EB4?style=for-the-badge
[vtk-url]: https://vtk.org/
[openvr-badge]: https://img.shields.io/badge/OpenVR-000000?style=for-the-badge&logo=steam&logoColor=white
[openvr-url]: https://github.com/ValveSoftware/openvr
[cmake-badge]: https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white
[cmake-url]: https://cmake.org/
[doxygen-badge]: https://img.shields.io/badge/Doxygen-2C4AA8?style=for-the-badge&logo=doxygen&logoColor=white
[doxygen-url]: https://www.doxygen.nl/
