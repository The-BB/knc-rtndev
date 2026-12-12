# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2011-2026 Entware

include $(TOPDIR)/rules.mk

PKG_NAME:=entr
PKG_VERSION:=5.9
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=$(PKG_VERSION)
PKG_SOURCE_URL:=https://github.com/eradman/entr
PKG_MIRROR_HASH:=3f02c53edcfdf9607e7e804d6b8e3c4c8af25078fdab0648bff0376c5d27d2c9

PKG_MAINTAINER:=Entware team, https://entware.net
PKG_LICENSE:=ISC
PKG_LICENSE_FILES:=LICENSE

include $(INCLUDE_DIR)/package.mk

define Package/entr
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=run arbitrary commands when files change
  URL:=https://eradman.com/entrproject/
endef

define Package/entr/description
 A utility for running arbitrary commands when files change.
endef

MAKE_FLAGS += -f Makefile.linux

Build/Configure:=:

define Package/entr/install
	$(INSTALL_DIR) $(1)/opt/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/entr $(1)/opt/bin
endef

$(eval $(call BuildPackage,entr))
