# SPDX-License-Identifier: GPL-2.0-only
#
# Copyright (C) 2011-2026 Entware

include $(TOPDIR)/rules.mk

PKG_NAME:=python-regex
PKG_VERSION:=2026.9.29
PKG_RELEASE:=1

PYPI_NAME:=regex
PKG_HASH:=8b5fcc4771732191b2b7d1dd68d8f0353f47f8d90b6150f6dce58bf1112442cb

PKG_MAINTAINER:=Entware team, https://entware.net
PKG_LICENSE:=Apache-2.0 CNRI-Python
PKG_LICENSE_FILES:=LICENSE.txt

include $(TOPDIR)/feeds/packages/lang/python/pypi.mk
include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/python/python3-package.mk

define Package/python3-regex
  SECTION:=lang
  CATEGORY:=Languages
  SUBMENU:=Python
  TITLE:=alternative regular expression module, to replace re
  URL:=https://github.com/mrabarnett/mrab-regex
  DEPENDS:=+python3-codecs +python3-urllib
endef

define Package/python3-regex/description
 This regex implementation is backwards-compatible with the standard
 're' module, but offers additional functionality.
endef

define Package/python3-regex/postrm
#!/bin/sh

rm -rf $(PYTHON3_PKG_DIR)/$(PYPI_NAME)
rm -rf $(PYTHON3_PKG_DIR)/$(PYPI_NAME)-$(PKG_VERSION).dist-info
endef

$(eval $(call Py3Package,python3-regex))
$(eval $(call BuildPackage,python3-regex))
