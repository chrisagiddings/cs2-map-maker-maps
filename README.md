# cs2-map-maker-maps

Real-world Cities: Skylines II maps produced by
[cs2-map-maker](https://github.com/chrisagiddings/cs2-map-maker).

Each map lives in its own folder named `{City name} - {short-hash}`, where the hash is
derived from the inputs that define the map (centre, exaggeration, sea level, channel
settings), so two maps with the same name never collide and re-publishing the same
configuration updates the same folder.

```
Chattanooga - a4f662m/
├── README.md                    # height scale, sea level, centre, import steps
├── Chattanooga_heightmap.png    # 4096 x 4096 16-bit playable heightmap (14.336 km)
├── Chattanooga_worldmap.png     # 4096 x 4096 16-bit world map (57.344 km)
├── Chattanooga_qa.png           # QA contact sheet
├── Chattanooga_manifest.json    # full run record
└── resources/                   # 256 x 256 resource masks, when present
```

## Git LFS

Heightmaps (`*_heightmap.png`, `*_worldmap.png`) and finished CS2 map files (`*.cok`) are
stored with [Git LFS](https://git-lfs.com/). To get real files instead of small pointer
stubs, install git-lfs (bundled with Git for Windows) and run once:

```
git lfs install
```

before cloning, or `git lfs pull` inside an existing clone. Alternatively download any map
folder from the GitHub web UI, which serves the real files.

GitHub's free LFS tier is 1 GB of storage and 1 GB of bandwidth per month; each map is roughly
60 MB, so that is about 15 maps stored and 15 full downloads a month before a data pack is needed.

## Importing a map

1. Copy the `*_heightmap.png` and `*_worldmap.png` into
   `%USERPROFILE%\AppData\LocalLow\Colossal Order\Cities Skylines II\Heightmaps\`.
2. In the CS2 map editor, import the heightmap, then the world map.
3. Set the **height scale** to the value in the map's README (also in the manifest).

## Maps

<!-- maps:start -->
| Map | Centre | Height scale | Sea level | Exag. | Buildable | Relief | QA | Published |
|---|---|---|---|---|---|---|---|---|
| [Chattanooga - 109bf4e](Chattanooga%20-%20109bf4e/) | 35.0456, -85.3097 | **610 m** | 63 m | ×1.00 | 51% | 485 m | [QA](Chattanooga%20-%20109bf4e/Chattanooga_qa.png) | 2026-09-05 |
| [Chisinau - 44c129b](Chisinau%20-%2044c129b/) | 47.0105, 28.8638 | **410 m** | 38 m | ×1.00 | 64% | 210 m | [QA](Chisinau%20-%2044c129b/Chisinau_qa.png) | 2026-09-05 |
<!-- maps:end -->

## License and credits

[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Credit Giddy and link to this repo. The data the maps are made from has its own terms, listed in
[LICENSE](LICENSE), so keep these credits when you share a map:

- **Chattanooga:** elevation from USGS 3DEP, rivers from USGS NHDPlus HR.
- **Chisinau:** produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018
  provided under COPERNICUS by the European Union and ESA; all rights reserved. Rivers ©
  [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), and from
  [HydroRIVERS](https://www.hydrosheds.org/products/hydrorivers).
