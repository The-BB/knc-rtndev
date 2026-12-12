# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2011-2026 Entware

include $(TOPDIR)/rules.mk

PKG_NAME:=iprange
PKG_VERSION:=2.1.1
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/firehol/iprange/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=f584257a28facf080a2853d480fa341a230f5eb54237a00e1ac0499eb00b1e14

PKG_LICENSE:=GPL-2.0-or-later
PKG_LICENSE_FILES:=COPYING
PKG_MAINTAINER:=Entware team, https://entware.net

PKG_FIXUP:=autoreconf

include $(INCLUDE_DIR)/package.mk

define Package/iprange
  SECTION:=net
  CATEGORY:=Network
  TITLE:=manage IP ranges
  URL:=http://firehol.org
endef

define Package/iprange/description
 Manage IP ranges.
endef

CONFIGURE_ARGS += \
	--disable-man

define Package/iprange/install
	$(INSTALL_DIR) $(1)/opt/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/iprange $(1)/opt/bin
endef

$(eval $(call BuildPackage,iprange))
