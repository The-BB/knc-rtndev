# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2011-2026 Entware

include $(TOPDIR)/rules.mk

PKG_NAME:=multitail
PKG_VERSION:=7.1.6
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=$(PKG_VERSION)
PKG_SOURCE_URL:=https://github.com/folkertvanheusden/multitail
PKG_MIRROR_HASH:=993446dd19c4c1cf424489652b3246c277141147b8877679e9517243538e6f4c

PKG_MAINTAINER:=Entware team, https://entware.net
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

define Package/multitail
  SECTION:=utils
  CATEGORY:=Utilities
  TITLE:=log file monitor
  URL:=https://www.vanheusden.com/multitail
  DEPENDS:=+libncursesw
endef

define Package/multitail/description
 MultiTail allows you to monitor logfiles and command output in
 multiple windows in a terminal, colorize, filter and merge.
endef

define Package/multitail/conffiles
/opt/etc/multitail.conf
endef

define Package/multitail/install
	$(INSTALL_DIR) $(1)/opt/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/opt/bin/multitail $(1)/opt/bin
	$(INSTALL_DIR) $(1)/opt/etc
	$(INSTALL_CONF) $(PKG_INSTALL_DIR)/opt/etc/multitail.conf.new \
		$(1)/opt/etc/multitail.conf
endef

$(eval $(call BuildPackage,multitail))
