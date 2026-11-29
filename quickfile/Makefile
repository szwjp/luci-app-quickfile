#
# Copyright (C) 2015-2016 OpenWrt.org
# Copyright (C) 2026 sbwml <admin@cooluc.com>
#
# This is free software, licensed under the Apache License, Version 2.0.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=quickfile
PKG_VERSION:=2.0.9
PKG_RELEASE:=7

# Upstream ships the backend as a source tarball (Rust + Axum); there is no
# prebuilt binary for 2.x. This repository compiles that source in CI (see
# .github/workflows/build.yml) and packages the result. The compiled tree is
# not pristine upstream: two local modifications are applied (xz2 switched to
# its "static" feature, and quickfile/patches/0001-auth-try-all-session-cookies),
# so the binary does not correspond bit for bit to the source at the pinned
# hash. Both modifications are listed in docs/build.md and the release notes.
#
# The upstream tarball is verified twice: the hash below is checked by the CI
# build before the source is unpacked, and the compiled binary's sha256 is
# recorded in the release notes.
PKG_SOURCE:=quickfile-src-$(PKG_VERSION).tar.xz
PKG_SOURCE_URL:=https://r2.cooluc.com/source
PKG_HASH:=f73204997e3a572f05e303be1cfb7bb82a03bd3a2a5052a9b9d3217a00233f3b
PKG_BUILD_DIR:=$(BUILD_DIR)/quickfile-src-$(PKG_VERSION)

PKG_MAINTAINER:=sbwml <admin@cooluc.com>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=rust/host
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/rust/rust-package.mk

define Package/quickfile
	SECTION:=net
	CATEGORY:=Network
	SUBMENU:=Web Servers/Proxies
	TITLE:=Quick File Manager
	# This repository publishes x86_64 only. liblzma is listed because an
	# in-tree build (feeds/luci/quickfile) links the system liblzma, while
	# the CI build bundles it into a static binary.
	DEPENDS:=+libc +liblzma @TARGET_x86_64
	URL:=https://git.cooluc.com/sbwml/quickfile
endef

define Package/quickfile/description
  A high-performance, lightweight web file manager built with Rust (Axum) and Vue 3,
  featuring an integrated terminal and multimedia preview, tailored for embeddedsystems
  and the OpenWrt ecosystem.
endef

CARGO_PKG_VARS += QUICKFILE_VERSION=v$(PKG_VERSION)-r$(PKG_RELEASE)

define Package/quickfile/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/bin/quickfile $(1)/usr/bin/

	$(INSTALL_DIR) $(1)/etc/init.d $(1)/etc/nginx/conf.d
	$(INSTALL_BIN) $(CURDIR)/files/quickfile.init $(1)/etc/init.d/quickfile
	$(INSTALL_CONF) $(CURDIR)/files/quickfile.locations $(1)/etc/nginx/conf.d/quickfile.locations
endef

# An upgrade replaces /usr/bin/quickfile but the daemon keeps running the old
# inode, so without a restart the router serves the previous binary until the
# next reboot. default_postinst only calls "start", which is a no-op for an
# already-running procd service. This block is appended after default_postinst
# by include/package-pack.mk (apk-based builds), so a fresh install still goes
# through enable+start first and the restart here is harmless.
define Package/quickfile/postinst
#!/bin/sh
[ -n "$${IPKG_INSTROOT}" ] || {
	if pidof quickfile >/dev/null 2>&1 || /etc/init.d/quickfile enabled 2>/dev/null; then
		/etc/init.d/quickfile restart >/dev/null 2>&1 || true
	fi
}
exit 0
endef

$(eval $(call RustBinPackage,quickfile))
$(eval $(call BuildPackage,quickfile))
