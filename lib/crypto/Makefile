# SPDX-License-Identifier: GPL-2.0

obj-$(CONFIG_CRYPTO_LIB_BLAKE2S_GENERIC)	+= libblake2s-generic.o
libblake2s-generic-y				+= blake2s-generic.o

obj-$(CONFIG_CRYPTO_LIB_BLAKE2S)		+= libblake2s.o
libblake2s-y					+= blake2s.o

ifneq ($(CONFIG_CRYPTO_MANAGER_DISABLE_TESTS),y)
libblake2s-y					+= blake2s-selftest.o
endif
