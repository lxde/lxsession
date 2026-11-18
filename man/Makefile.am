man_MANS = \
	lxsession.1 \
	lxsession-logout.1 \
	lxclipboard.1 \
	lxlock.1 \
	lxsession-default.1 \
	lxsession-default-terminal.1 \
	lxsession-default-apps.1 \
	lxsettings-daemon.1 \
	lxsession-edit.1 \
	lxsession-db.1 \
	lxsession-xdg-autostart.1

if HAVE_POLKIT
man_MANS += \
	lxpolkit.1
endif

man_XMANS = \
	lxsession.xml \
	lxsession-logout.xml

EXTRA_DIST = \
	$(man_MANS) \
	$(man_XMANS)


if ENABLE_REGENERATE_MAN

lxsession.1: lxsession.xml
	$(XSLTPROC) -nonet http://docbook.sourceforge.net/release/xsl/current/manpages/docbook.xsl $<

lxsession-logout.1: lxsession-logout.xml
	$(XSLTPROC) -nonet http://docbook.sourceforge.net/release/xsl/current/manpages/docbook.xsl $<        
	sed -i "s:|@@:|\n.br\n.ti +18\n:" $@

CLEANFILES = lxsession.1 \
	lxsession-logout.1

endif


