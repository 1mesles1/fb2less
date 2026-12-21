# Maintainer: 1mesles1 <https://github.com/1mesles1>

pkgname=fb2less
pkgver=1.0.8
pkgrel=1
pkgdesc="Advanced console reader (FB2, EPUB, TXT) with multi-language support and TTS"
arch=('any')
url="https://github.com/1mesles1/fb2less"
license=('GPL3')
depends=('python' 'speech-dispatcher')
optdepends=(
  'espeak-ng: alternative lightweight speech engine'
  'rhvoice: high-quality speech engine (highly recommended for Russian language)'
)
makedepends=('git' 'python-build' 'python-installer' 'python-setuptools' 'python-wheel')

# Ссылка соберется автоматически из переменной url
source=("$pkgname-$pkgver.tar.gz::https://github.com/1mesles1/fb2less/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('SKIP')

build() {
    cd "$srcdir/$pkgname-$pkgver"
    python -m build --wheel --no-isolation
}

package() {
    cd "$srcdir/$pkgname-$pkgver"
    python -m installer --destdir="$pkgdir" dist/*.whl
    install -Dm644 fb2less.1 "$pkgdir/usr/share/man/man1/fb2less.1"
    install -Dm644 fb2less.ru.1 "$pkgdir/usr/share/man/ru/man1/fb2less.1"
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}

optdepends=(
  'espeak-ng: alternative lightweight speech engine'
  'rhvoice: high-quality speech engine (highly recommended for Russian language)'
  'piper-tts: offline neural text-to-speech engine'
  'ffmpeg: audiobook export to OGG/MP3'
)

