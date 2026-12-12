# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2011-2026 Entware

include $(TOPDIR)/rules.mk

PKG_NAME:=mqtt-exec
PKG_VERSION:=0.7.1
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=v$(PKG_VERSION)
PKG_SOURCE_URL:=https://github.com/ncopa/mqtt-exec
PKG_MIRROR_HASH:=35bc7abd226f5ef8c7cb0025fd2ce3e5f9ddfd0bdf0ddc2d49ed5fd4ac1e11f4

PKG_MAINTAINER:=Entware team, https://entware.net
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

include $(INCLUDE_DIR)/package.mk

define Package/mqtt-exec
  SECTION:=net
  CATEGORY:=Network
  TITLE:=mqtt subscriber that executes a command
  URL:=https://github.com/ncopa/mqtt-exec
  DEPENDS:=+libmosquitto-ssl
endef

define Package/mqtt-exec/description
 A simple mqtt subscriber that executes a command on mqtt messages.
endef

define Package/mqtt-exec/install
	$(INSTALL_DIR) $(1)/opt/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/mqtt-exec $(1)/opt/bin
endef

$(eval $(call BuildPackage,mqtt-exec))
