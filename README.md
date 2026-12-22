# TiTiler on NRP Nautilus

Map tile servers for GLEN apps and other SchmidtDSE and Boettiger Lab maps, running in
namespace `schmidtdse` on the NRP Nautilus cluster.
NRP deletes Deployments after 2 weeks in namespaces not on its exception list for
permanent services; `schmidtdse` is being added to that list. Until it is, these
Deployments would be deleted 2 weeks after they were created.

| Directory | Service | Host |
|---|---|---|
| `titiler/` | TiTiler for COGs and STAC items, behind a shared nginx tile cache | `titiler.nrp-nautilus.io` |
| `titiler-stacapi/` | Mosaics of Earth Search STAC API searches (Sentinel-2) | `titiler-stac.nrp-nautilus.io` |

Both servers' tiles go through the nginx cache in `titiler/cache.yaml`, which keeps them
on a persistent volume shared by every replica.

## Deploy

```bash
kubectl apply -k titiler
kubectl apply -k titiler-stacapi
```

Each directory is a kustomization. Its Python module is built into a ConfigMap whose name
carries a content hash, so a changed module rolls that deployment's pods. Changes to
`titiler/nginx.conf` are reloaded in place; the commands are at the top of
`titiler/kustomization.yaml`.

## Sizing

Both deployments use the burst setup: requests of 1 core and 2 GiB, which NRP's usage
policy never checks, and higher limits for drawing tiles. This only holds while a pod's
memory stays inside its request, so caches, thread pools and workers have fixed sizes:

- GDAL block cache 128 MB and HTTP range cache 64 MiB per worker.
- titiler-stacapi: at most 8 read threads, 64 cached searches and 3 workers, with each
  worker restarted after about 300 requests.

Under load tests (10,000 COG tiles per TiTiler pod, 600 Sentinel-2 mosaic tiles per
titiler-stacapi pod), memory peaked at about 1.1 GiB and 1.6 GiB per pod. Check any
change to requests or worker settings against NRP's policy before applying it.

## Named colormaps

`colormap_name` accepts rio-tiler's built-in names and any colormap stored as
`public-titiler/colormaps/<name>.json` on s3-west. See `titiler/colormaps_bucket.py`.

## History

This deployment lived in `titiler/` and `titiler-stacapi/` of
[boettiger-lab/nautilus](https://github.com/boettiger-lab/nautilus) until December 2026.
Its history was carried over; pull request numbers in older commit messages refer to that
repository.
