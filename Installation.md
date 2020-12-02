## DENT build and install process

DENT is built on top of the Open Network Linux (ONL) infrastructure.
For detailed builder preparation and build process details please refer to [docs/Building.md](docs/Building.md)

### Build
* Clone the dentOS repositories including all their sub-modules 
* cd dentOS
* docker/tools/onlbuilder -9
* source setup.env
* apt-cacher-ng
* make arm64 (currently the only supported platform)

### Installation
* Use ONIE enabled platform to install the ONIE binary produced by the above build.