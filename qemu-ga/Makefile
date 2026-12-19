# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2026 Entware
#
# QEMU 11 dropped 32-bit build hosts and 11.1 requires GCC 10.4.

include $(TOPDIR)/rules.mk

PKG_NAME:=qemu-ga
PKG_VERSION:=10.2.4
PKG_RELEASE:=1

PKG_SOURCE:=qemu-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/qemu/qemu/tar.gz/refs/tags/v$(PKG_VERSION)?
PKG_HASH:=b3d8e8ed4d34ddba38c388a8da294ed71fa6e6f84e07a7da333e5ab4a6955802

PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_VERSION)

PKG_MAINTAINER:=Entware team, https://entware.net
PKG_LICENSE:=GPL-2.0-or-later
PKG_LICENSE_FILES:=COPYING COPYING.LIB LICENSE

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/nls.mk
include $(INCLUDE_DIR)/meson.mk

PKG_UNPACK += --strip-components=1 -C $(PKG_BUILD_DIR)

define Package/qemu-ga
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=QEMU Guest Agent
  URL:=https://www.qemu.org/
  DEPENDS:=+glib2
endef

define Package/qemu-ga/description
 The QEMU Guest Agent is a daemon intended to be run within virtual machines.
 It allows the hypervisor host to perform various operations in the guest.
endef

KEYCODEMAPDB_VERSION:=f5772a62ec52591ff6870b7e8ef32482371f22c6
KEYCODEMAPDB_SOURCE:=keycodemapdb-$(KEYCODEMAPDB_VERSION).tar.gz

define Download/keycodemapdb
  FILE:=$(KEYCODEMAPDB_SOURCE)
  URL:=https://codeload.github.com/qemu/keycodemapdb/tar.gz/$(KEYCODEMAPDB_VERSION)?
  HASH:=d014b53382dbb17b8196ad12f50de7f20d0ef1b9f7d54b0be51a6cbb14209195
endef

MESON_ARGS += \
	-Daudio_drv_list='' \
	-Dcoroutine_backend=sigaltstack \
	-Ddocs=disabled \
	-Dguest_agent=enabled \
	-Dinstall_blobs=false \
	-Dkeyring=disabled \
	-Dlibvduse=disabled \
	-Dqom_cast_debug=false \
	-Dtcg=disabled \
	-Dtools=disabled \
	-Dtpm=disabled \
	-Dtrace_backends=nop \
	-Dvhost_user=disabled

define Build/Prepare
	$(call Build/Prepare/Default)
	$(INSTALL_DIR) $(PKG_BUILD_DIR)/subprojects/keycodemapdb
	$(TAR) -xf $(DL_DIR)/$(KEYCODEMAPDB_SOURCE) --strip-components=1 \
		-C $(PKG_BUILD_DIR)/subprojects/keycodemapdb
	$(SED) 's|@PKG_BUILD_DIR@|$(PKG_BUILD_DIR)|g; \
		s|@STAGING_DIR_HOST@|$(STAGING_DIR_HOST)|g' \
			$(PKG_BUILD_DIR)/openwrt-build/config-host.mak
endef

define Package/qemu-ga/install
	$(INSTALL_DIR) $(1)/opt/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/opt/bin/qemu-ga $(1)/opt/bin
endef

$(eval $(call Download,keycodemapdb))
$(eval $(call BuildPackage,qemu-ga))
