include $(TOPDIR)/rules.mk

PKG_NAME:=chirpstack
PKG_VERSION:=4.20.2
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/chirpstack/chirpstack/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=62aa69e7ddbb16dee83edbb8ec2d7169188bd0d4153dc987da5d5fc910045476

PKG_MAINTAINER:=Orne Brocaar <info@brocaar.com>
PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_DEPENDS:=rust/host protobuf/host node-pnpm/host

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/rust/rust-package.mk

export CXX:=$(TARGET_CXX_NOCACHE)
export BINDGEN_EXTRA_CLANG_ARGS:=--sysroot=$(TOOLCHAIN_DIR)

CARGO_VARS += \
	PROTOC=$(STAGING_DIR_HOSTPKG)/bin/protoc

RUSTC_LDFLAGS +=-latomic

# librdkafka (always linked, through rdkafka-sys) compiles a unit test that names FE_DIVBYZERO and FE_INVALID, which
# musl's fenv.h does not define on soft-float MIPS (ramips): with them 0 the test's feclearexcept/fetestexcept take an
# empty mask. Nothing else in the build uses them.
TARGET_CFLAGS += -DFE_DIVBYZERO=0 -DFE_INVALID=0

define Package/chirpstack
	SECTION:=chirpstack
	CATEGORY:=ChirpStack
	TITLE:=ChirpStack
	URL:=https://github.com/chirpstack/chirpstack
	DEPENDS:=+libatomic +libsqlite3 +openssl-util
endef

define Package/chirpstack/description
	ChirpStack
endef

define Package/chirpstack/conffiles
	/etc/config/chirpstack
endef

define Package/chirpstack/install
	$(INSTALL_DIR) $(1)/etc/config
	$(INSTALL_CONF) ./files/chirpstack.config $(1)/etc/config/chirpstack

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/chirpstack.init $(1)/etc/init.d/chirpstack

	$(INSTALL_DIR) $(1)/etc/chirpstack
	$(INSTALL_DATA) $(PKG_BUILD_DIR)/chirpstack/configuration/region_*.toml $(1)/etc/chirpstack

	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/bin/* $(1)/usr/bin

	$(INSTALL_DIR) $(1)/etc/nginx/conf.d
	$(INSTALL_DATA) ./files/chirpstack.nginx $(1)/etc/nginx/conf.d/chirpstack.locations

	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_DATA) ./files/uci-defaults/90_set_random_api_key $(1)/etc/uci-defaults/90_set_random_api_key

	$(INSTALL_DIR) $(1)/opt/chirpstack
	$(INSTALL_BIN) ./files/backup.sh $(1)/opt/chirpstack/backup.sh
	$(INSTALL_BIN) ./files/restore.sh $(1)/opt/chirpstack/restore.sh
endef

define Build/Prepare
	$(call Build/Prepare/Default)
	mkdir -p $(PKG_BUILD_DIR)/.cargo
	cp ./files/cargo.config.toml $(PKG_BUILD_DIR)/.cargo/config.toml
endef

define Build/Compile
	(cd $(PKG_BUILD_DIR)/ui && \
		pnpm install && \
		pnpm add @chirpstack/chirpstack-api-grpc-web@$(PKG_VERSION) && \
		pnpm build \
	)
	$(call Build/Compile/Cargo,chirpstack,--no-default-features --features sqlite)
endef

$(eval $(call RustBinPackage,chirpstack))
$(eval $(call BuildPackage,chirpstack))
