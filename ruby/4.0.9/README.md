# Installation

```bash
## Commands used for installing the software
wget https://cache.ruby-lang.org/pub/ruby/4.0/ruby-4.0.9.tar.gz
tar xvfz ruby-4.0.9.tar.gz
mkdir rubyinstall
cd ruby-4.0.9/
./configure --prefix=/jhpce/shared/libd/core/ruby/4.0.9/rubyinstall

#---
#Configuration summary for ruby version 4.0.9
#   * Installation prefix: /jhpce/shared/libd/core/ruby/4.0.9/rubyinstall
#   * exec prefix:         ${prefix}
#   * arch:                x86_64-linux
#   * site arch:           ${arch}
#   * RUBY_BASE_NAME:      ruby
#   * ruby lib prefix:     ${libdir}/${RUBY_BASE_NAME}
#   * site libraries path: ${rubylibprefix}/${sitearch}
#   * vendor path:         ${rubylibprefix}/vendor_ruby
#   * target OS:           linux
#   * compiler:            gcc
#   * with thread:         pthread
#   * with coroutine:      amd64
#   * with modular GC:     no
#   * enable shared libs:  no
#   * dynamic library ext: so
#   * CFLAGS:              ${hardenflags}  ${optflags} ${debugflags} ${warnflags}
#   * LDFLAGS:             -L. -fstack-protector-strong -rdynamic -Wl,-export-dynamic
#   * DLDFLAGS:            -Wl,--compress-debug-sections=zlib
#   * optflags:            -O3 -fno-fast-math
#   * debugflags:          -ggdb3
#   * warnflags:           -Wall -Wextra -Wdeprecated-declarations -Wdiv-by-zero -Wduplicated-cond -Wimplicit-function-declaration -Wimplicit-int -Wpointer-arith \
#                          -Wwrite-strings -Wold-style-definition -Wimplicit-fallthrough=0 -Wmissing-noreturn -Wno-cast-function-type -Wno-constant-logical-operand \
#                          -Wno-long-long -Wno-missing-field-initializers -Wno-overlength-strings -Wno-packed-bitfield-compat -Wno-parentheses-equality -Wno-self-assign \
#                          -Wno-tautological-compare -Wno-unused-parameter -Wno-unused-value -Wsuggest-attribute=format -Wsuggest-attribute=noreturn -Wunused-variable \
#                          -Wmisleading-indentation -Wundef
#   * hardenflags:         -fstack-protector-strong -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=2
#   * strip command:       strip -S -x
#   * install doc:         rdoc
#   * YJIT support:        no
#   * ZJIT support:        no
#   * man page type:       doc
#---

make
make install

## Ignore all downloaded/installed files
cd ..
rm ruby-4.0.9.tar.gz
echo "rubyinstall" >> .gitignore
echo "ruby-*" >> .gitignore

chmod -R 775 .

## Version control files
git add .gitignore
git add README.md
```

# Reproducibility

```bash
## Evaluate the following commands
module list
date
echo "User: ${USER}"
echo "Hostname: ${HOSTNAME}"
```

```bash
$ module list

Currently Loaded Modules:
  1) JHPCE_ROCKY9_DEFAULT_ENV   2) JHPCE_tools/3.0   3) rmate/1.5.10

$ date
Tue Dec  1 11:25:02 AM EST 2026
$ echo "User: ${USER}"
User: rmiller
$ echo "Hostname: ${HOSTNAME}"
Hostname: transfer-01.cm.cluster
```
