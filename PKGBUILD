pkgname=python-fastjsonschema
pkgver=2.21.2
pkgrel=1
pkgdesc="Fast JSON schema validator for Python"
arch=('x86_64')
url="https://github.com/horejsek/python-fastjsonschema"
license=('BSD-3-Clause')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/horejsek/python-fastjsonschema/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(3757b049728580d516c0af50e11eed050c8e2c1815b221954c635bde455dcc78)

build() {
    cd ${pkgname}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
