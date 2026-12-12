######################################
# Toolchain
CROSS_COMPILE ?=x86_64-linux-gnu-
CC = $(CROSS_COMPILE)gcc 
READELF = $(CROSS_COMPILE)readelf

######################################
# Flags

CFLAGS ?= -O3 -Wall -Wextra -Wpedantic
#LDFLAGS ?= -Wl,-z,max-page-size=0x4000

######################################
# Shared lib (message)
SHARED_LIB_NAME = message
SHARED_LIB_SRCS = message.c 
SHARED_LIB_HEADER = $(SHARED_LIB_SRCS:.c=.h)
SHARED_LIB_OBJS = $(SHARED_LIB_SRCS:.c=.o)
SHARED_LIB = lib$(SHARED_LIB_NAME).so

SHARED_LIB_CFLAGS = $(CFLAGS) -fPIC
SHARED_LIB_LDFLAGS = $(LDFLAGS) -shared -Wl,-soname,$(SHARED_LIB)
SHARED_LIB_LDLIBS = $(LDLIBS)

######################################
# Target
#
TARGET_SRCS = main.c
TARGET_OBJS = $(TARGET_SRCS:.c=.o)
TARGET = hello

TARGET_CFLAGS = $(CFLAGS)
TARGET_LDFLAGS = $(LDFLAGS) -L. -Wl,-rpath,'$$ORIGIN'
TARGET_LDLIBS = $(LDLIBS) -l$(SHARED_LIB_NAME)

OBJS = $(TARGET_OBJS) $(SHARED_LIB_OBJS)

.PHONY: clean

#######################################
# Rules

# Make builds shared lib and target
all:    $(SHARED_LIB) $(TARGET)
	@echo  Successfully builded target and shared library

# @: Output named as $(TARGET)
#
$(TARGET): $(TARGET_OBJS) $(SHARED_LIB)
	$(CC) $(TARGET_LDFLAGS) -o $@ $(TARGET_OBJS) $(TARGET_LDLIBS)

# @: Output named as $(SHARED_LIB)
# -shared: Produce a shared library
# $^: Expands to all prerequisites (in this case $(SHARED_LIB_OBJS))
#
$(SHARED_LIB): $(SHARED_LIB_OBJS) 
	$(CC) $(SHARED_LIB_LDFLAGS) -o $@ $^ $(SHARED_LIB_LDLIBS)


# compile source files to object files

$(SHARED_LIB_OBJS) $(TARGET_OBJS): $(SHARED_LIB_HEADER)
$(SHARED_LIB_OBJS): private CFLAGS := $(SHARED_LIB_CFLAGS)
$(TARGET_OBJS): private CFLAGS := $(TARGET_CFLAGS)

# this is a suffix replacement rule for building .o's from .c's
# it uses automatic variables $<: the name of the prerequisite of
# the rule(a .c file) and $@: the name of the target of the rule (a .o file) 
#
.c.o:
	$(CC) $(CFLAGS) -c $<  -o $@

inspect: all
	file $(TARGET) 
	file $(SHARED_LIB)
	$(READELF) -d $(TARGET)

clean:
	$(RM) $(TARGET) $(SHARED_LIB) $(OBJS)


