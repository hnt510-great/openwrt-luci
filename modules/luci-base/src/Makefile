%.o: %.c
	$(CC) $(CPPFLAGS) $(CFLAGS) $(FPIC) -DNDEBUG -c -o $@ $<

contrib/lemon: contrib/lemon.c contrib/lempar.c
	cc -std=gnu17 -o contrib/lemon $<

lib/plural_formula.c: lib/plural_formula.y contrib/lemon
	./contrib/lemon -q $<

lib/lmo.c: lib/plural_formula.c

core.so: lib/luci.o lib/lmo.o lib/plural_formula.o
	$(CC) $(LDFLAGS) -shared -lcrypt -o $@ $^

# Recompute the revision and branch supplied by the invoking make.
.PHONY: version.uc
version.uc:
	echo "export const revision = '$(LUCI_VERSION)', branch = '$(LUCI_GITBRANCH)';" > $@

clean:
	rm -f contrib/lemon lib/*.o lib/plural_formula.c lib/plural_formula.h *.o core.so jsmin po2lmo version.uc

jsmin: jsmin.o
	$(CC) $(LDFLAGS) -o $@ $^

po2lmo: po2lmo.o lib/lmo.o lib/plural_formula.o
	$(CC) $(LDFLAGS) -o $@ $^

compile: core.so version.uc

install: compile
	mkdir -p $(DESTDIR)/usr/lib/ucode/luci
	cp core.so $(DESTDIR)/usr/lib/ucode/luci/core.so

	mkdir -p $(DESTDIR)/usr/share/ucode/luci
	cp version.uc $(DESTDIR)/usr/share/ucode/luci/version.uc

	# ubusd rejects group-writable ACL files; do not inherit checkout modes.
	mkdir -p $(DESTDIR)/usr/share/acl.d
	install -m 0644 ../root/usr/share/acl.d/luci-base.json $(DESTDIR)/usr/share/acl.d/luci-base.json
