# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2018-2026 Entware

include $(TOPDIR)/rules.mk

PKG_NAME:=patchelf
PKG_VERSION:=0.19.2
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_VERSION:=$(PKG_VERSION)
PKG_SOURCE_URL:=https://github.com/NixOS/patchelf
PKG_MIRROR_HASH:=641aca41b9589c12000ec87e734e436512686ae41d4771b276ebf33263c374ee

PKG_MAINTAINER:=Entware team, https://entware.net
PKG_LICENSE:=GPL-3.0-only
PKG_LICENSE_FILES:=COPYING

PKG_FIXUP:=autoreconf
PKG_INSTALL:=1

include $(INCLUDE_DIR)/package.mk

define Package/patchelf
  SECTION:=devel
  CATEGORY:=Development
  TITLE:=patchelf
  URL:=https://nixos.org/patchelf.html
  DEPENDS:=+libstdcpp
endef

define Package/patchelf/description
 A small utility to modify the dynamic linker and RPATH of ELF executables.
endef

define Package/patchelf/install
	$(INSTALL_DIR) $(1)/opt/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/opt/bin/patchelf $(1)/opt/bin
endef

$(eval $(call BuildPackage,patchelf))
