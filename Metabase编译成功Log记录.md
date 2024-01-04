

```bash

cal@DESKTOP-P2INCU7:~/metabase/bin$ ./build.sh
Clearing outdated .cpcache directories if needed...
.cpcache directories are up to date.
DEBUG StatusConsoleListener Apache Log4j Core 2.22 initializing configuration org.apache.logging.log4j.core.config.properties.PropertiesConfiguration@3c782696
DEBUG StatusConsoleListener PluginManager 'Core' found 135 plugins
DEBUG StatusConsoleListener PluginManager 'Level' found 0 plugins
DEBUG StatusConsoleListener PluginManager 'Lookup' found 16 plugins
DEBUG StatusConsoleListener Building Plugin[name=root, class=org.apache.logging.log4j.core.config.LoggerConfig$RootLogger].
DEBUG StatusConsoleListener PluginManager 'TypeConverter' found 27 plugins
DEBUG StatusConsoleListener LoggerConfig$RootLogger$Builder(additivity="null", level="DEBUG", levelAndRefs="null", includeLocation="null", ={}, ={}, Configuration, Filter=null)
DEBUG StatusConsoleListener Building Plugin[name=loggers, class=org.apache.logging.log4j.core.config.LoggersPlugin].
DEBUG StatusConsoleListener createLoggers(={root})
DEBUG StatusConsoleListener Building Plugin[name=appenders, class=org.apache.logging.log4j.core.config.AppendersPlugin].
DEBUG StatusConsoleListener createAppenders(={})
DEBUG StatusConsoleListener Configuration org.apache.logging.log4j.core.config.properties.PropertiesConfiguration@3c782696 initialized
DEBUG StatusConsoleListener Starting configuration org.apache.logging.log4j.core.config.properties.PropertiesConfiguration@3c782696
DEBUG StatusConsoleListener Started configuration org.apache.logging.log4j.core.config.properties.PropertiesConfiguration@3c782696 OK.
DEBUG StatusConsoleListener Shutting down OutputStreamManager SYSTEM_OUT.false.false-1
DEBUG StatusConsoleListener OutputStream closed
DEBUG StatusConsoleListener Shut down OutputStreamManager SYSTEM_OUT.false.false-1, all resources released: true
DEBUG StatusConsoleListener Appender DefaultConsole-1 stopped with status true
DEBUG StatusConsoleListener Stopped org.apache.logging.log4j.core.config.DefaultConfiguration@505d3c86 OK
DEBUG StatusConsoleListener Registering MBean org.apache.logging.log4j2:type=67424e82
DEBUG StatusConsoleListener Registering MBean org.apache.logging.log4j2:type=67424e82,component=StatusLogger
DEBUG StatusConsoleListener Registering MBean org.apache.logging.log4j2:type=67424e82,component=ContextSelector
DEBUG StatusConsoleListener Registering MBean org.apache.logging.log4j2:type=67424e82,component=Loggers,name=
DEBUG StatusConsoleListener org.apache.logging.log4j.core.util.SystemClock supports precise timestamps.
DEBUG StatusConsoleListener Reconfiguration complete for context[name=67424e82] at URI jar:file:/home/cal/.m2/repository/com/metabase/athena-jdbc/2.0.35/athena-jdbc-2.0.35.jar!/log4j2.properties (org.apache.logging.log4j.core.LoggerContext@5f206ae2) with optional ClassLoader: null
DEBUG StatusConsoleListener Shutdown hook enabled. Registering a new one.
DEBUG StatusConsoleListener LoggerContext[name=67424e82, org.apache.logging.log4j.core.LoggerContext@5f206ae2] started OK.
DEBUG StatusConsoleListener AsyncLogger.ThreadNameStrategy=UNCACHED (user specified null, default is UNCACHED)
DEBUG StatusConsoleListener org.apache.logging.log4j.core.util.SystemClock supports precise timestamps.
$ "git" "symbolic-ref" "--short" "HEAD"
  master
$ "git" "describe" "--abbrev=0" "--tags"
  fatal: No names found, cannot describe anything.
Running build steps for Community (OSS) Edition version UNKNOWN: version, translations, frontend, licenses, drivers, uberjar
  Delete /home/cal/metabase/resources/version.properties if exists
    Deleted /home/cal/metabase/resources/version.properties.
  Generate version.properties file for version UNKNOWN
    $ "git" "show-ref" "--head" "--hash=7" "head"
      7296b12
    $ "git" "log" "-1" "--pretty=%ad" "--date=short"
      2023-12-29
    version.properties generated successfully.
  Create i18n artifacts
    Create resources/locales.clj
      Delete /home/cal/metabase/resources/locales.clj if exists
        Deleted /home/cal/metabase/resources/locales.clj.
    Delete /home/cal/metabase/resources/i18n if exists
      Deleted /home/cal/metabase/resources/i18n.
    Delete /home/cal/metabase/resources/frontend_client/app/locales if exists
      Deleted /home/cal/metabase/resources/frontend_client/app/locales.
    Create artifacts for locale "ar"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/ar.json from /home/cal/metabase/locales/ar.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          Create directory /home/cal/metabase/resources/frontend_client/app/locales
        Delete /home/cal/metabase/resources/frontend_client/app/locales/ar.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/ar.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/ar.edn from /home/cal/metabase/locales/ar.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          Create directory /home/cal/metabase/resources/i18n
        Delete /home/cal/metabase/resources/i18n/ar.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/ar.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "ar" created successfully.
    Create artifacts for locale "ar-SA"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/ar_SA.json from /home/cal/metabase/locales/ar-SA.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/ar_SA.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/ar_SA.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/ar-SA.edn from /home/cal/metabase/locales/ar-SA.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/ar-SA.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/ar-SA.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "ar-SA" created successfully.
    Create artifacts for locale "bg"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/bg.json from /home/cal/metabase/locales/bg.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/bg.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/bg.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/bg.edn from /home/cal/metabase/locales/bg.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/bg.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/bg.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "bg" created successfully.
    Create artifacts for locale "ca"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/ca.json from /home/cal/metabase/locales/ca.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/ca.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/ca.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/ca.edn from /home/cal/metabase/locales/ca.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/ca.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/ca.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "ca" created successfully.
    Create artifacts for locale "cs"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/cs.json from /home/cal/metabase/locales/cs.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/cs.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/cs.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/cs.edn from /home/cal/metabase/locales/cs.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/cs.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/cs.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "cs" created successfully.
    Create artifacts for locale "de"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/de.json from /home/cal/metabase/locales/de.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/de.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/de.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/de.edn from /home/cal/metabase/locales/de.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/de.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/de.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "de" created successfully.
    Create artifacts for locale "es"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/es.json from /home/cal/metabase/locales/es.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/es.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/es.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/es.edn from /home/cal/metabase/locales/es.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/es.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/es.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "es" created successfully.
    Create artifacts for locale "fa"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/fa.json from /home/cal/metabase/locales/fa.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/fa.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/fa.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/fa.edn from /home/cal/metabase/locales/fa.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/fa.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/fa.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "fa" created successfully.
    Create artifacts for locale "fi"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/fi.json from /home/cal/metabase/locales/fi.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/fi.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/fi.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/fi.edn from /home/cal/metabase/locales/fi.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/fi.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/fi.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "fi" created successfully.
    Create artifacts for locale "fr"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/fr.json from /home/cal/metabase/locales/fr.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/fr.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/fr.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/fr.edn from /home/cal/metabase/locales/fr.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/fr.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/fr.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "fr" created successfully.
    Create artifacts for locale "id"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/id.json from /home/cal/metabase/locales/id.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/id.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/id.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/id.edn from /home/cal/metabase/locales/id.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/id.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/id.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "id" created successfully.
    Create artifacts for locale "it"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/it.json from /home/cal/metabase/locales/it.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/it.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/it.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/it.edn from /home/cal/metabase/locales/it.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/it.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/it.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "it" created successfully.
    Create artifacts for locale "ja"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/ja.json from /home/cal/metabase/locales/ja.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/ja.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/ja.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/ja.edn from /home/cal/metabase/locales/ja.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/ja.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/ja.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "ja" created successfully.
    Create artifacts for locale "ko"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/ko.json from /home/cal/metabase/locales/ko.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/ko.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/ko.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/ko.edn from /home/cal/metabase/locales/ko.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/ko.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/ko.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "ko" created successfully.
    Create artifacts for locale "lv"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/lv.json from /home/cal/metabase/locales/lv.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/lv.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/lv.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/lv.edn from /home/cal/metabase/locales/lv.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/lv.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/lv.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "lv" created successfully.
    Create artifacts for locale "nb"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/nb.json from /home/cal/metabase/locales/nb.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/nb.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/nb.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/nb.edn from /home/cal/metabase/locales/nb.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/nb.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/nb.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "nb" created successfully.
    Create artifacts for locale "nl"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/nl.json from /home/cal/metabase/locales/nl.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/nl.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/nl.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/nl.edn from /home/cal/metabase/locales/nl.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/nl.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/nl.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "nl" created successfully.
    Create artifacts for locale "pl"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/pl.json from /home/cal/metabase/locales/pl.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/pl.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/pl.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/pl.edn from /home/cal/metabase/locales/pl.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/pl.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/pl.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "pl" created successfully.
    Create artifacts for locale "pt-BR"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/pt_BR.json from /home/cal/metabase/locales/pt-BR.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/pt_BR.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/pt_BR.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/pt-BR.edn from /home/cal/metabase/locales/pt-BR.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/pt-BR.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/pt-BR.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "pt-BR" created successfully.
    Create artifacts for locale "ru"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/ru.json from /home/cal/metabase/locales/ru.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/ru.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/ru.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/ru.edn from /home/cal/metabase/locales/ru.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/ru.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/ru.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "ru" created successfully.
    Create artifacts for locale "sk"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/sk.json from /home/cal/metabase/locales/sk.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/sk.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/sk.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/sk.edn from /home/cal/metabase/locales/sk.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/sk.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/sk.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "sk" created successfully.
    Create artifacts for locale "sq"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/sq.json from /home/cal/metabase/locales/sq.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/sq.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/sq.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/sq.edn from /home/cal/metabase/locales/sq.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/sq.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/sq.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "sq" created successfully.
    Create artifacts for locale "sr"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/sr.json from /home/cal/metabase/locales/sr.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/sr.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/sr.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/sr.edn from /home/cal/metabase/locales/sr.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/sr.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/sr.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "sr" created successfully.
    Create artifacts for locale "sv"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/sv.json from /home/cal/metabase/locales/sv.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/sv.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/sv.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/sv.edn from /home/cal/metabase/locales/sv.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/sv.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/sv.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "sv" created successfully.
    Create artifacts for locale "tr"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/tr.json from /home/cal/metabase/locales/tr.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/tr.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/tr.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/tr.edn from /home/cal/metabase/locales/tr.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/tr.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/tr.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "tr" created successfully.
    Create artifacts for locale "uk"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/uk.json from /home/cal/metabase/locales/uk.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/uk.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/uk.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/uk.edn from /home/cal/metabase/locales/uk.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/uk.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/uk.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "uk" created successfully.
    Create artifacts for locale "vi"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/vi.json from /home/cal/metabase/locales/vi.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/vi.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/vi.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/vi.edn from /home/cal/metabase/locales/vi.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/vi.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/vi.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "vi" created successfully.
    Create artifacts for locale "zh"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/zh.json from /home/cal/metabase/locales/zh.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/zh.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/zh.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/zh.edn from /home/cal/metabase/locales/zh.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/zh.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/zh.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "zh" created successfully.
    Create artifacts for locale "zh-CN"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/zh_CN.json from /home/cal/metabase/locales/zh-CN.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/zh_CN.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/zh_CN.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/zh-CN.edn from /home/cal/metabase/locales/zh-CN.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/zh-CN.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/zh-CN.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "zh-CN" created successfully.
    Create artifacts for locale "zh-HK"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/zh_HK.json from /home/cal/metabase/locales/zh-HK.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/zh_HK.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/zh_HK.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/zh-HK.edn from /home/cal/metabase/locales/zh-HK.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/zh-HK.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/zh-HK.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "zh-HK" created successfully.
    Create artifacts for locale "zh-TW"
      Create frontend artifact /home/cal/metabase/resources/frontend_client/app/locales/zh_TW.json from /home/cal/metabase/locales/zh-TW.po
        Create directory /home/cal/metabase/resources/frontend_client/app/locales if it does not exist
          /home/cal/metabase/resources/frontend_client/app/locales already exists.
        Delete /home/cal/metabase/resources/frontend_client/app/locales/zh_TW.json if exists
          Don't need to delete /home/cal/metabase/resources/frontend_client/app/locales/zh_TW.json, file does not exist.
        Write JSON
          Wrote 4374 messages.
      Create backend artifact /home/cal/metabase/resources/i18n/zh-TW.edn from /home/cal/metabase/locales/zh-TW.po
        Create directory /home/cal/metabase/resources/i18n if it does not exist
          /home/cal/metabase/resources/i18n already exists.
        Delete /home/cal/metabase/resources/i18n/zh-TW.edn if exists
          Don't need to delete /home/cal/metabase/resources/i18n/zh-TW.edn, file does not exist.
        Write EDN file
          Wrote 2396 messages.
      Artifacts for locale "zh-TW" created successfully.
    Translation resources built successfully.
  Build frontend with MB_EDITION=oss
    Run 'yarn' to download javascript dependencies
      $ "yarn"
        yarn install v1.22.21
        $ echo $npm_execpath | grep -q yarn || echo '\033[0;33mSorry, npm is not supported. Please use Yarn (https://yarnpkg.com/).\033[0m'
        [1/5] Validating package.json...
        [2/5] Resolving packages...
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^2.2.3"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^2.2.3"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^1.0.1"
        warning Resolution field "set-value@4.0.1" is incompatible with requested version "set-value@^2.0.0"
        warning Resolution field "unset-value@2.0.1" is incompatible with requested version "unset-value@^1.0.0"
        warning Resolution field "set-value@4.0.1" is incompatible with requested version "set-value@^2.0.1"
        warning Resolution field "nth-check@2.0.1" is incompatible with requested version "nth-check@^1.0.2"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^1.0.1"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^6.0.1"
        success Already up-to-date.
        $ husky install
        husky - Git hooks installed
        Done in 1.16s.
    Build frontend
      $ "yarn" "build-release"
        yarn run v1.22.21
        $ yarn build-release:cljs && yarn build-release:js
        $ yarn && yarn clean-release:cljs && shadow-cljs release app
        $ echo $npm_execpath | grep -q yarn || echo '\033[0;33mSorry, npm is not supported. Please use Yarn (https://yarnpkg.com/).\033[0m'
        [1/5] Validating package.json...
        [2/5] Resolving packages...
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^2.2.3"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^2.2.3"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^1.0.1"
        warning Resolution field "set-value@4.0.1" is incompatible with requested version "set-value@^2.0.0"
        warning Resolution field "unset-value@2.0.1" is incompatible with requested version "unset-value@^1.0.0"
        warning Resolution field "set-value@4.0.1" is incompatible with requested version "set-value@^2.0.1"
        warning Resolution field "nth-check@2.0.1" is incompatible with requested version "nth-check@^1.0.2"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^1.0.1"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^6.0.1"
        success Already up-to-date.
        $ husky install
        husky - Git hooks installed
        $ rm -rf target/cljs_release/*
        shadow-cljs - config: /home/cal/metabase/shadow-cljs.edn
        shadow-cljs - starting via "clojure"
        [:app] Compiling ...
        2024-01-03 08:00:48,222 INFO metabase.util :: Maximum memory available to JVM: 1.9 GB
        operator.clj:172 recur arg for primitive local: sum is not matching primitive, had: Object, needed: long
        Auto-boxing loop arg: sum
        [:app] Build completed. (243 files, 0 compiled, 0 warnings, 59.00s)
        $ yarn && WEBPACK_BUNDLE=production NODE_OPTIONS=--max-old-space-size=8196 webpack --bail
        $ echo $npm_execpath | grep -q yarn || echo '\033[0;33mSorry, npm is not supported. Please use Yarn (https://yarnpkg.com/).\033[0m'
        [1/5] Validating package.json...
        [2/5] Resolving packages...
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^2.2.3"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^2.2.3"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^1.0.1"
        warning Resolution field "set-value@4.0.1" is incompatible with requested version "set-value@^2.0.0"
        warning Resolution field "unset-value@2.0.1" is incompatible with requested version "unset-value@^1.0.0"
        warning Resolution field "set-value@4.0.1" is incompatible with requested version "set-value@^2.0.1"
        warning Resolution field "nth-check@2.0.1" is incompatible with requested version "nth-check@^1.0.2"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^1.0.1"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^6.0.1"
        success Already up-to-date.
        $ husky install
        husky - Git hooks installed
        assets by status 9.78 MiB [cached] 99 assets
        assets by path . 9.82 MiB
          assets by path *.js 9.82 MiB
            asset app-main.eb15d4b6c8eef731673d.js 3.97 MiB [emitted] [immutable] [minimized] [big] (name: app-main) 1 related asset
            asset app-public.e1eb02342dba9250336c.js 2.92 MiB [emitted] [immutable] [minimized] [big] (name: app-public) 1 related asset
            asset app-embed.6c1d409521e4abae6b92.js 2.92 MiB [emitted] [immutable] [minimized] [big] (name: app-embed) 1 related asset
          assets by status 5.94 KiB [compared for emit]
            asset ../../public.html 1.98 KiB [emitted] [compared for emit]
            asset ../../embed.html 1.98 KiB [emitted] [compared for emit]
            asset ../../index.html 1.98 KiB [emitted] [compared for emit]
        Entrypoint app-main [big] 9.53 MiB (38.3 MiB) = runtime.545c8d3d785dfb555c1b.js 3.97 KiB vendor.52270e90a22ac035dae1.js 5.45 MiB app-main.4503fc81bc1a36e5d621.css 105 KiB app-main.eb15d4b6c8eef731673d.js 3.97 MiB 66 auxiliary assets
        Entrypoint app-public [big] 8.47 MiB (33.9 MiB) = runtime.545c8d3d785dfb555c1b.js 3.97 KiB vendor.52270e90a22ac035dae1.js 5.45 MiB app-public.b21719785d8971f4e962.css 98.6 KiB app-public.e1eb02342dba9250336c.js 2.92 MiB 66 auxiliary assets
        Entrypoint app-embed [big] 8.47 MiB (33.9 MiB) = runtime.545c8d3d785dfb555c1b.js 3.97 KiB vendor.52270e90a22ac035dae1.js 5.45 MiB app-embed.b21719785d8971f4e962.css 98.6 KiB app-embed.6c1d409521e4abae6b92.js 2.92 MiB 66 auxiliary assets
        Entrypoint styles 70.9 KiB (37 KiB) = runtime.545c8d3d785dfb555c1b.js 3.97 KiB styles.8a9ff558af160872a8af.css 66.7 KiB styles.5d140ad664bae3d0b99e.js 274 bytes 27 auxiliary assets
        orphan modules 14.7 MiB (javascript) 3.9 MiB (asset) 1.89 KiB (runtime) [orphan] 5949 modules
        runtime modules 9.25 KiB 18 modules
        built modules 25.7 MiB (javascript) 180 KiB (css/mini-extract) 1.53 KiB (asset) [built]
          modules by path ../../../ 13.3 MiB (javascript) 17.8 KiB (css/mini-extract) 1.53 KiB (asset)
            modules by path ../../../node_modules/ 11.9 MiB (javascript) 17.8 KiB (css/mini-extract) 1359 modules
            modules by path ../../../target/cljs_release/*.js 1.4 MiB 163 modules
            ../../../resources/frontend_client/app/assets/img/no_results.svg 42 bytes (javascript) 1.53 KiB (asset) [built] [code generated] [build time executed]
          modules by path ./ 11.9 MiB (javascript) 162 KiB (css/mini-extract)
            javascript modules 11.9 MiB 419 modules
            css modules 162 KiB 30 modules
          modules by path ../metabase-lib/ 506 KiB 67 modules
          modules by path ../metabase-types/ 2.66 KiB
            ../metabase-types/guards/dashboard.ts 67 bytes [built] [code generated]
            ../metabase-types/guards/index.ts + 6 modules 2.59 KiB [built] [code generated]
          + 12 modules

        WARNING in asset size limit: The following asset(s) exceed the recommended size limit (244 KiB).
        This can impact web performance.
        Assets:
          app-main.eb15d4b6c8eef731673d.js (3.97 MiB)
          app-public.e1eb02342dba9250336c.js (2.92 MiB)
          app-embed.6c1d409521e4abae6b92.js (2.92 MiB)
          vendor.52270e90a22ac035dae1.js (5.45 MiB)

        WARNING in entrypoint size limit: The following entrypoint(s) combined asset size exceeds the recommended limit (244 KiB). This can impact web performance.
        Entrypoints:
          app-main (9.53 MiB)
              runtime.545c8d3d785dfb555c1b.js
              vendor.52270e90a22ac035dae1.js
              app-main.4503fc81bc1a36e5d621.css
              app-main.eb15d4b6c8eef731673d.js
          app-public (8.47 MiB)
              runtime.545c8d3d785dfb555c1b.js
              vendor.52270e90a22ac035dae1.js
              app-public.b21719785d8971f4e962.css
              app-public.e1eb02342dba9250336c.js
          app-embed (8.47 MiB)
              runtime.545c8d3d785dfb555c1b.js
              vendor.52270e90a22ac035dae1.js
              app-embed.b21719785d8971f4e962.css
              app-embed.6c1d409521e4abae6b92.js

        webpack 5.85.0 compiled with 2 warnings in 87612 ms
        Done in 172.12s.
    Build static viz
      $ "yarn" "build-static-viz"
        yarn run v1.22.21
        $ yarn && yarn build-release:cljs && WEBPACK_BUNDLE=production webpack --config webpack.static-viz.config.js
        $ echo $npm_execpath | grep -q yarn || echo '\033[0;33mSorry, npm is not supported. Please use Yarn (https://yarnpkg.com/).\033[0m'
        [1/5] Validating package.json...
        [2/5] Resolving packages...
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^2.2.3"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^2.2.3"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^1.0.1"
        warning Resolution field "set-value@4.0.1" is incompatible with requested version "set-value@^2.0.0"
        warning Resolution field "unset-value@2.0.1" is incompatible with requested version "unset-value@^1.0.0"
        warning Resolution field "set-value@4.0.1" is incompatible with requested version "set-value@^2.0.1"
        warning Resolution field "nth-check@2.0.1" is incompatible with requested version "nth-check@^1.0.2"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^1.0.1"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^6.0.1"
        success Already up-to-date.
        $ husky install
        husky - Git hooks installed
        $ yarn && yarn clean-release:cljs && shadow-cljs release app
        $ echo $npm_execpath | grep -q yarn || echo '\033[0;33mSorry, npm is not supported. Please use Yarn (https://yarnpkg.com/).\033[0m'
        [1/5] Validating package.json...
        [2/5] Resolving packages...
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^2.2.3"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^2.2.3"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^1.0.1"
        warning Resolution field "set-value@4.0.1" is incompatible with requested version "set-value@^2.0.0"
        warning Resolution field "unset-value@2.0.1" is incompatible with requested version "unset-value@^1.0.0"
        warning Resolution field "set-value@4.0.1" is incompatible with requested version "set-value@^2.0.1"
        warning Resolution field "nth-check@2.0.1" is incompatible with requested version "nth-check@^1.0.2"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^2.0.0"
        warning Resolution field "json5@2.2.2" is incompatible with requested version "json5@^1.0.1"
        warning Resolution field "ansi-regex@5.0.1" is incompatible with requested version "ansi-regex@^6.0.1"
        success Already up-to-date.
        $ husky install
        husky - Git hooks installed
        $ rm -rf target/cljs_release/*
        shadow-cljs - config: /home/cal/metabase/shadow-cljs.edn
        shadow-cljs - starting via "clojure"
        [:app] Compiling ...
        2024-01-03 08:03:47,671 INFO metabase.util :: Maximum memory available to JVM: 1.9 GB
        operator.clj:172 recur arg for primitive local: sum is not matching primitive, had: Object, needed: long
        Auto-boxing loop arg: sum
        [:app] Build completed. (243 files, 0 compiled, 0 warnings, 67.38s)
        asset lib-static-viz.bundle.js 3.19 MiB [emitted] [minimized] [big] (name: lib-static-viz)
        asset ../../../../.github/static-viz-sources.yaml 13 KiB [compared for emit]
        orphan modules 2.13 MiB [orphan] 1070 modules
        runtime modules 1.31 KiB 6 modules
        built modules 4.3 MiB [built]
          modules by path ../../../node_modules/ 1.96 MiB 217 modules
          modules by path ../../../target/cljs_release/*.js 893 KiB
            ../../../target/cljs_release/metabase.types.js 19.2 KiB [built] [code generated]
            ../../../target/cljs_release/cljs_env.js 2.96 KiB [built] [code generated]
            ../../../target/cljs_release/cljs.core.js 217 KiB [built] [code generated]
            ../../../target/cljs_release/clojure.set.js 1.61 KiB [built] [code generated]
            ../../../target/cljs_release/metabase.types.coercion_hierarchies.js 1.56 KiB [built] [code generated]
            ../../../target/cljs_release/metabase.util.malli.js 318 bytes [built] [code generated]
            ../../../target/cljs_release/metabase.util.js 18.5 KiB [built] [code generated]
            ../../../target/cljs_release/metabase.shared.util.currency.js 25.4 KiB [built] [code generated]
            + 64 modules
          ./static-viz/index.js + 453 modules 1.47 MiB [built] [code generated]
        webpack 5.85.0 compiled successfully in 10378 ms
        Done in 102.99s.
    Frontend built successfully.
  Generate backend license information from jar files

    License information generated at /home/cal/metabase/resources/license-backend-third-party.txt
  Run `yarn licenses generate-disclaimer`
    $ "yarn" "licenses" "generate-disclaimer"
  Building all drivers (:oss edition)
    Build driver :oracle (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/oracle/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/oracle/target/jar.
        Delete /home/cal/metabase/resources/modules/oracle.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/oracle.metabase-driver.jar.
      Copy :oracle source files
        Copying files in ["/home/cal/metabase/modules/drivers/oracle/src" "/home/cal/metabase/modules/drivers/oracle/resources"]
        Copied files in 2 directories in 40 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/oracle/src" "/home/cal/metabase/modules/drivers/oracle/resources"] to /home/cal/metabase/modules/drivers/oracle/target/jar
        Create directory /home/cal/metabase/modules/drivers/oracle/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/oracle/target/jar already exists.
        Compiling namespaces [metabase.driver.oracle]
operator.clj:172 recur arg for primitive local: sum is not matching primitive, had: Object, needed: long
Auto-boxing loop arg: sum
Reflection warning, clojurewerkz/quartzite/triggers.clj:85:6 - call to method forJob on org.quartz.TriggerBuilder can't be resolved (argument types: unknown).
Reflection warning, clojurewerkz/quartzite/scheduler.clj:254:3 - call to method checkExists on org.quartz.Scheduler can't be resolved (argument types: unknown).
DEBUG StatusConsoleListener Log4jBridgeHandler init. with: suffix='null', lvlProp=true, instance=org.apache.logging.log4j.jul.Log4jBridgeHandler@1deba9fd


        Compiled 1 namespace(s) in 44862 ms.
      Write :oracle :oss uberjar -> /home/cal/metabase/resources/modules/oracle.metabase-driver.jar
        Determine which dependencies to include
Building uber jar: /home/cal/metabase/resources/modules/oracle.metabase-driver.jar
        Created uberjar in 62 ms.
      Built :oracle driver in 44989 ms.
      Verify :oracle driver
        Check /home/cal/metabase/resources/modules/oracle.metabase-driver.jar contains init class file metabase/driver/oracle__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/oracle.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/oracle.metabase-driver.jar does not contain Clojure core classes
        :oracle driver verification successful.
    Build driver :sqlite (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/sqlite/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/sqlite/target/jar.
        Delete /home/cal/metabase/resources/modules/sqlite.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/sqlite.metabase-driver.jar.
      Copy :sqlite source files
        Copying files in ["/home/cal/metabase/modules/drivers/sqlite/src" "/home/cal/metabase/modules/drivers/sqlite/resources"]
        Copied files in 2 directories in 4 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/sqlite/src" "/home/cal/metabase/modules/drivers/sqlite/resources"] to /home/cal/metabase/modules/drivers/sqlite/target/jar
        Create directory /home/cal/metabase/modules/drivers/sqlite/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/sqlite/target/jar already exists.
        Compiling namespaces [metabase.driver.sqlite]
        Compiled 1 namespace(s) in 280 ms.
      Write :sqlite :oss uberjar -> /home/cal/metabase/resources/modules/sqlite.metabase-driver.jar
        Determine which dependencies to include
          SKIP    org.clojure/clojure (provided by metabase-core)
          SKIP    org.clojure/core.specs.alpha (provided by metabase-core)
          SKIP    org.clojure/spec.alpha (provided by metabase-core)
          SKIP    org.slf4j/slf4j-api (provided by metabase-core)
          INCLUDE org.xerial/sqlite-jdbc
Building uber jar: /home/cal/metabase/resources/modules/sqlite.metabase-driver.jar
        Created uberjar in 2315 ms.
      Built :sqlite driver in 2617 ms.
      Verify :sqlite driver
        Check /home/cal/metabase/resources/modules/sqlite.metabase-driver.jar contains init class file metabase/driver/sqlite__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/sqlite.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/sqlite.metabase-driver.jar does not contain Clojure core classes
        :sqlite driver verification successful.
    Build driver :bigquery-cloud-sdk (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/bigquery-cloud-sdk/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/bigquery-cloud-sdk/target/jar.
        Delete /home/cal/metabase/resources/modules/bigquery-cloud-sdk.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/bigquery-cloud-sdk.metabase-driver.jar.
      Copy :bigquery-cloud-sdk source files
        Copying files in ["/home/cal/metabase/modules/drivers/bigquery-cloud-sdk/src" "/home/cal/metabase/modules/drivers/bigquery-cloud-sdk/resources"]
        Copied files in 2 directories in 8 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/bigquery-cloud-sdk/src" "/home/cal/metabase/modules/drivers/bigquery-cloud-sdk/resources"] to /home/cal/metabase/modules/drivers/bigquery-cloud-sdk/target/jar
        Create directory /home/cal/metabase/modules/drivers/bigquery-cloud-sdk/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/bigquery-cloud-sdk/target/jar already exists.
        Compiling namespaces [metabase.driver.bigquery-cloud-sdk.common metabase.driver.bigquery-cloud-sdk.params metabase.driver.bigquery-cloud-sdk.query-processor metabase.driver.bigquery-cloud-sdk]
        Compiled 4 namespace(s) in 993 ms.
      Write :bigquery-cloud-sdk :oss uberjar -> /home/cal/metabase/resources/modules/bigquery-cloud-sdk.metabase-driver.jar
        Determine which dependencies to include
          SKIP    com.fasterxml.jackson.core/jackson-annotations (provided by metabase-core)
          SKIP    com.fasterxml.jackson.core/jackson-core (provided by metabase-core)
          SKIP    com.fasterxml.jackson.core/jackson-databind (provided by metabase-core)
          INCLUDE com.fasterxml.jackson.datatype/jackson-datatype-jsr310
          INCLUDE com.google.android/annotations
          INCLUDE com.google.api/api-common
          INCLUDE com.google.api/gax
          INCLUDE com.google.api/gax-grpc
          INCLUDE com.google.api/gax-httpjson
          INCLUDE com.google.api-client/google-api-client
          INCLUDE com.google.api.grpc/grpc-google-cloud-bigquerystorage-v1
          INCLUDE com.google.api.grpc/grpc-google-cloud-bigquerystorage-v1beta1
          INCLUDE com.google.api.grpc/grpc-google-cloud-bigquerystorage-v1beta2
          INCLUDE com.google.api.grpc/proto-google-cloud-bigquerystorage-v1
          INCLUDE com.google.api.grpc/proto-google-cloud-bigquerystorage-v1beta1
          INCLUDE com.google.api.grpc/proto-google-cloud-bigquerystorage-v1beta2
          INCLUDE com.google.api.grpc/proto-google-common-protos
          INCLUDE com.google.api.grpc/proto-google-iam-v1
          INCLUDE com.google.apis/google-api-services-bigquery
          INCLUDE com.google.auth/google-auth-library-credentials
          INCLUDE com.google.auth/google-auth-library-oauth2-http
          INCLUDE com.google.auto.value/auto-value
          INCLUDE com.google.cloud/google-cloud-bigquery
          INCLUDE com.google.cloud/google-cloud-bigquerystorage
          INCLUDE com.google.cloud/google-cloud-core
          INCLUDE com.google.cloud/google-cloud-core-http
          SKIP    com.google.code.findbugs/jsr305 (provided by metabase-core)
          INCLUDE com.google.code.gson/gson
          SKIP    com.google.errorprone/error_prone_annotations (provided by metabase-core)
          INCLUDE com.google.flatbuffers/flatbuffers-java
          SKIP    com.google.guava/failureaccess (provided by metabase-core)
          SKIP    com.google.guava/guava (provided by metabase-core)
          SKIP    com.google.guava/listenablefuture (provided by metabase-core)
          INCLUDE com.google.http-client/google-http-client
          INCLUDE com.google.http-client/google-http-client-apache-v2
          INCLUDE com.google.http-client/google-http-client-appengine
          INCLUDE com.google.http-client/google-http-client-gson
          SKIP    com.google.j2objc/j2objc-annotations (provided by metabase-core)
          INCLUDE com.google.oauth-client/google-oauth-client
          INCLUDE com.google.protobuf/protobuf-java
          INCLUDE com.google.protobuf/protobuf-java-util
          SKIP    commons-codec/commons-codec (provided by metabase-core)
          SKIP    commons-logging/commons-logging (provided by metabase-core)
          INCLUDE io.grpc/grpc-alts
          INCLUDE io.grpc/grpc-api
          INCLUDE io.grpc/grpc-auth
          INCLUDE io.grpc/grpc-context
          INCLUDE io.grpc/grpc-core
          INCLUDE io.grpc/grpc-googleapis
          INCLUDE io.grpc/grpc-grpclb
          INCLUDE io.grpc/grpc-inprocess
          INCLUDE io.grpc/grpc-netty-shaded
          INCLUDE io.grpc/grpc-protobuf
          INCLUDE io.grpc/grpc-protobuf-lite
          INCLUDE io.grpc/grpc-stub
          INCLUDE io.grpc/grpc-util
          INCLUDE io.netty/netty-buffer
          INCLUDE io.netty/netty-common
          INCLUDE io.opencensus/opencensus-api
          INCLUDE io.opencensus/opencensus-contrib-http-util
          INCLUDE io.perfmark/perfmark-api
          INCLUDE javax.annotation/javax.annotation-api
          INCLUDE org.apache.arrow/arrow-format
          INCLUDE org.apache.arrow/arrow-memory-core
          INCLUDE org.apache.arrow/arrow-memory-netty
          INCLUDE org.apache.arrow/arrow-vector
          SKIP    org.apache.httpcomponents/httpclient (provided by metabase-core)
          SKIP    org.apache.httpcomponents/httpcore (provided by metabase-core)
          INCLUDE org.checkerframework/checker-compat-qual
          SKIP    org.checkerframework/checker-qual (provided by metabase-core)
          SKIP    org.clojure/clojure (provided by metabase-core)
          SKIP    org.clojure/core.specs.alpha (provided by metabase-core)
          SKIP    org.clojure/spec.alpha (provided by metabase-core)
          INCLUDE org.codehaus.mojo/animal-sniffer-annotations
          INCLUDE org.conscrypt/conscrypt-openjdk-uber
          INCLUDE org.json/json
          SKIP    org.slf4j/slf4j-api (provided by metabase-core)
          SKIP    org.threeten/threeten-extra (provided by metabase-core)
          INCLUDE org.threeten/threetenbp
Building uber jar: /home/cal/metabase/resources/modules/bigquery-cloud-sdk.metabase-driver.jar
        Created uberjar in 4419 ms.
      Built :bigquery-cloud-sdk driver in 5450 ms.
      Verify :bigquery-cloud-sdk driver
        Check /home/cal/metabase/resources/modules/bigquery-cloud-sdk.metabase-driver.jar contains init class file metabase/driver/bigquery_cloud_sdk__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/bigquery-cloud-sdk.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/bigquery-cloud-sdk.metabase-driver.jar does not contain Clojure core classes
        :bigquery-cloud-sdk driver verification successful.
    Build driver :mongo (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/mongo/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/mongo/target/jar.
        Delete /home/cal/metabase/resources/modules/mongo.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/mongo.metabase-driver.jar.
      Copy :mongo source files
        Copying files in ["/home/cal/metabase/modules/drivers/mongo/src" "/home/cal/metabase/modules/drivers/mongo/resources"]
        Copied files in 2 directories in 11 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/mongo/src" "/home/cal/metabase/modules/drivers/mongo/resources"] to /home/cal/metabase/modules/drivers/mongo/target/jar
        Create directory /home/cal/metabase/modules/drivers/mongo/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/mongo/target/jar already exists.
        Compiling namespaces [metabase.driver.mongo.query-processor metabase.driver.mongo.util metabase.driver.mongo.execute metabase.driver.mongo.parameters metabase.driver.mongo]
WARNING: random-uuid already refers to: #'clojure.core/random-uuid in namespace: monger.util, being replaced by: #'monger.util/random-uuid
Warning: resetting Nippy thaw for custom type with id: :mongodb/ObjectId
        Compiled 5 namespace(s) in 1911 ms.
      Write :mongo :oss uberjar -> /home/cal/metabase/resources/modules/mongo.metabase-driver.jar
        Determine which dependencies to include
          INCLUDE clojurewerkz/support
          SKIP    com.google.code.findbugs/jsr305 (provided by metabase-core)
          SKIP    com.google.errorprone/error_prone_annotations (provided by metabase-core)
          SKIP    com.google.guava/failureaccess (provided by metabase-core)
          SKIP    com.google.guava/guava (provided by metabase-core)
          SKIP    com.google.guava/listenablefuture (provided by metabase-core)
          SKIP    com.google.j2objc/j2objc-annotations (provided by metabase-core)
          INCLUDE com.novemberain/monger
          SKIP    org.checkerframework/checker-qual (provided by metabase-core)
          SKIP    org.clojure/clojure (provided by metabase-core)
          SKIP    org.clojure/core.specs.alpha (provided by metabase-core)
          SKIP    org.clojure/spec.alpha (provided by metabase-core)
          INCLUDE org.mongodb/bson
          INCLUDE org.mongodb/mongodb-driver
          INCLUDE org.mongodb/mongodb-driver-core
Building uber jar: /home/cal/metabase/resources/modules/mongo.metabase-driver.jar
        Created uberjar in 613 ms.
      Built :mongo driver in 2581 ms.
      Verify :mongo driver
        Check /home/cal/metabase/resources/modules/mongo.metabase-driver.jar contains init class file metabase/driver/mongo__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/mongo.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/mongo.metabase-driver.jar does not contain Clojure core classes
        :mongo driver verification successful.
    Build driver :snowflake (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/snowflake/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/snowflake/target/jar.
        Delete /home/cal/metabase/resources/modules/snowflake.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/snowflake.metabase-driver.jar.
      Copy :snowflake source files
        Copying files in ["/home/cal/metabase/modules/drivers/snowflake/src" "/home/cal/metabase/modules/drivers/snowflake/resources"]
        Copied files in 2 directories in 6 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/snowflake/src" "/home/cal/metabase/modules/drivers/snowflake/resources"] to /home/cal/metabase/modules/drivers/snowflake/target/jar
        Create directory /home/cal/metabase/modules/drivers/snowflake/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/snowflake/target/jar already exists.
        Compiling namespaces [metabase.driver.snowflake]
        Compiled 1 namespace(s) in 392 ms.
      Write :snowflake :oss uberjar -> /home/cal/metabase/resources/modules/snowflake.metabase-driver.jar
        Determine which dependencies to include
          INCLUDE net.snowflake/snowflake-jdbc
          SKIP    org.clojure/clojure (provided by metabase-core)
          SKIP    org.clojure/core.specs.alpha (provided by metabase-core)
          SKIP    org.clojure/spec.alpha (provided by metabase-core)
Building uber jar: /home/cal/metabase/resources/modules/snowflake.metabase-driver.jar
        Created uberjar in 7439 ms.
      Built :snowflake driver in 7860 ms.
      Verify :snowflake driver
        Check /home/cal/metabase/resources/modules/snowflake.metabase-driver.jar contains init class file metabase/driver/snowflake__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/snowflake.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/snowflake.metabase-driver.jar does not contain Clojure core classes
        :snowflake driver verification successful.
    Build driver :googleanalytics (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/googleanalytics/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/googleanalytics/target/jar.
        Delete /home/cal/metabase/resources/modules/googleanalytics.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/googleanalytics.metabase-driver.jar.
      Copy :googleanalytics source files
        Copying files in ["/home/cal/metabase/modules/drivers/googleanalytics/src" "/home/cal/metabase/modules/drivers/googleanalytics/resources"]
        Copied files in 2 directories in 7 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/googleanalytics/src" "/home/cal/metabase/modules/drivers/googleanalytics/resources"] to /home/cal/metabase/modules/drivers/googleanalytics/target/jar
        Create directory /home/cal/metabase/modules/drivers/googleanalytics/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/googleanalytics/target/jar already exists.
        Compiling namespaces [metabase.driver.google metabase.driver.googleanalytics.client metabase.driver.googleanalytics.metadata metabase.driver.googleanalytics.query-processor metabase.driver.googleanalytics.execute metabase.driver.googleanalytics]
        Compiled 6 namespace(s) in 1121 ms.
      Write :googleanalytics :oss uberjar -> /home/cal/metabase/resources/modules/googleanalytics.metabase-driver.jar
        Determine which dependencies to include
          SKIP    com.fasterxml.jackson.core/jackson-core (provided by metabase-core)
          INCLUDE com.google.api-client/google-api-client
          INCLUDE com.google.apis/google-api-services-analytics
          SKIP    com.google.code.findbugs/jsr305 (provided by metabase-core)
          INCLUDE com.google.code.gson/gson
          SKIP    com.google.errorprone/error_prone_annotations (provided by metabase-core)
          SKIP    com.google.guava/failureaccess (provided by metabase-core)
          SKIP    com.google.guava/guava (provided by metabase-core)
          SKIP    com.google.guava/listenablefuture (provided by metabase-core)
          INCLUDE com.google.http-client/google-http-client
          INCLUDE com.google.http-client/google-http-client-apache-v2
          INCLUDE com.google.http-client/google-http-client-gson
          INCLUDE com.google.http-client/google-http-client-jackson2
          SKIP    com.google.j2objc/j2objc-annotations (provided by metabase-core)
          INCLUDE com.google.oauth-client/google-oauth-client
          SKIP    commons-codec/commons-codec (provided by metabase-core)
          SKIP    commons-logging/commons-logging (provided by metabase-core)
          INCLUDE io.grpc/grpc-context
          INCLUDE io.opencensus/opencensus-api
          INCLUDE io.opencensus/opencensus-contrib-http-util
          SKIP    org.apache.httpcomponents/httpclient (provided by metabase-core)
          SKIP    org.apache.httpcomponents/httpcore (provided by metabase-core)
          SKIP    org.checkerframework/checker-qual (provided by metabase-core)
          SKIP    org.clojure/clojure (provided by metabase-core)
          SKIP    org.clojure/core.specs.alpha (provided by metabase-core)
          SKIP    org.clojure/spec.alpha (provided by metabase-core)
Building uber jar: /home/cal/metabase/resources/modules/googleanalytics.metabase-driver.jar
        Created uberjar in 319 ms.
      Built :googleanalytics driver in 1466 ms.
      Verify :googleanalytics driver
        Check /home/cal/metabase/resources/modules/googleanalytics.metabase-driver.jar contains init class file metabase/driver/googleanalytics__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/googleanalytics.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/googleanalytics.metabase-driver.jar does not contain Clojure core classes
        :googleanalytics driver verification successful.
    Build driver :druid (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/druid/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/druid/target/jar.
        Delete /home/cal/metabase/resources/modules/druid.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/druid.metabase-driver.jar.
      Copy :druid source files
        Copying files in ["/home/cal/metabase/modules/drivers/druid/src" "/home/cal/metabase/modules/drivers/druid/resources"]
        Copied files in 2 directories in 9 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/druid/src" "/home/cal/metabase/modules/drivers/druid/resources"] to /home/cal/metabase/modules/drivers/druid/target/jar
        Create directory /home/cal/metabase/modules/drivers/druid/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/druid/target/jar already exists.
        Compiling namespaces [metabase.driver.druid.js metabase.driver.druid.query-processor metabase.driver.druid.execute metabase.driver.druid.client metabase.driver.druid.sync metabase.driver.druid]
        Compiled 6 namespace(s) in 1068 ms.
      Write :druid :oss uberjar -> /home/cal/metabase/resources/modules/druid.metabase-driver.jar
        Determine which dependencies to include
          SKIP    org.clojure/clojure (provided by metabase-core)
          SKIP    org.clojure/core.specs.alpha (provided by metabase-core)
          SKIP    org.clojure/spec.alpha (provided by metabase-core)
Building uber jar: /home/cal/metabase/resources/modules/druid.metabase-driver.jar
        Created uberjar in 65 ms.
      Built :druid driver in 1167 ms.
      Verify :druid driver
        Check /home/cal/metabase/resources/modules/druid.metabase-driver.jar contains init class file metabase/driver/druid__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/druid.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/druid.metabase-driver.jar does not contain Clojure core classes
        :druid driver verification successful.
    Build driver :sparksql (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/sparksql/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/sparksql/target/jar.
        Delete /home/cal/metabase/resources/modules/sparksql.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/sparksql.metabase-driver.jar.
      Copy :sparksql source files
        Copying files in ["/home/cal/metabase/modules/drivers/sparksql/src" "/home/cal/metabase/modules/drivers/sparksql/resources"]
        Copied files in 2 directories in 6 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/sparksql/src" "/home/cal/metabase/modules/drivers/sparksql/resources"] to /home/cal/metabase/modules/drivers/sparksql/target/jar
        Create directory /home/cal/metabase/modules/drivers/sparksql/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/sparksql/target/jar already exists.
        Compiling namespaces [metabase.driver.hive-like.fixed-hive-connection metabase.driver.hive-like metabase.driver.sparksql]
        Compiled 3 namespace(s) in 287 ms.
      Write :sparksql :oss uberjar -> /home/cal/metabase/resources/modules/sparksql.metabase-driver.jar
        Determine which dependencies to include
          INCLUDE commons-lang/commons-lang
          INCLUDE jakarta.annotation/jakarta.annotation-api
          INCLUDE jakarta.servlet/jakarta.servlet-api
          INCLUDE org.apache.arrow/arrow-vector
          SKIP    org.apache.commons/commons-lang3 (provided by metabase-core)
          INCLUDE org.apache.curator/curator-client
          INCLUDE org.apache.curator/curator-framework
          INCLUDE org.apache.hive/hive-common
          INCLUDE org.apache.hive/hive-jdbc
          INCLUDE org.apache.hive/hive-serde
          INCLUDE org.apache.hive/hive-service
          INCLUDE org.apache.hive/hive-service-rpc
          INCLUDE org.apache.httpcomponents.client5/httpclient5
          INCLUDE org.apache.httpcomponents.core5/httpcore5
          INCLUDE org.apache.httpcomponents.core5/httpcore5-h2
          INCLUDE org.apache.thrift/libthrift
          SKIP    org.clojure/clojure (provided by metabase-core)
          SKIP    org.clojure/core.specs.alpha (provided by metabase-core)
          SKIP    org.clojure/spec.alpha (provided by metabase-core)
          SKIP    org.slf4j/slf4j-api (provided by metabase-core)
Building uber jar: /home/cal/metabase/resources/modules/sparksql.metabase-driver.jar
        Created uberjar in 1300 ms.
      Built :sparksql driver in 1602 ms.
      Verify :sparksql driver
        Check /home/cal/metabase/resources/modules/sparksql.metabase-driver.jar contains init class file metabase/driver/sparksql__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/sparksql.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/sparksql.metabase-driver.jar does not contain Clojure core classes
        :sparksql driver verification successful.
    Build driver :vertica (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/vertica/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/vertica/target/jar.
        Delete /home/cal/metabase/resources/modules/vertica.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/vertica.metabase-driver.jar.
      Copy :vertica source files
        Copying files in ["/home/cal/metabase/modules/drivers/vertica/src" "/home/cal/metabase/modules/drivers/vertica/resources"]
        Copied files in 2 directories in 3 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/vertica/src" "/home/cal/metabase/modules/drivers/vertica/resources"] to /home/cal/metabase/modules/drivers/vertica/target/jar
        Create directory /home/cal/metabase/modules/drivers/vertica/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/vertica/target/jar already exists.
        Compiling namespaces [metabase.driver.vertica]
        Compiled 1 namespace(s) in 155 ms.
      Write :vertica :oss uberjar -> /home/cal/metabase/resources/modules/vertica.metabase-driver.jar
        Determine which dependencies to include
Building uber jar: /home/cal/metabase/resources/modules/vertica.metabase-driver.jar
        Created uberjar in 15 ms.
      Built :vertica driver in 178 ms.
      Verify :vertica driver
        Check /home/cal/metabase/resources/modules/vertica.metabase-driver.jar contains init class file metabase/driver/vertica__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/vertica.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/vertica.metabase-driver.jar does not contain Clojure core classes
        :vertica driver verification successful.
    Build driver :presto-jdbc (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/presto-jdbc/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/presto-jdbc/target/jar.
        Delete /home/cal/metabase/resources/modules/presto-jdbc.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/presto-jdbc.metabase-driver.jar.
      Copy :presto-jdbc source files
        Copying files in ["/home/cal/metabase/modules/drivers/presto-jdbc/src" "/home/cal/metabase/modules/drivers/presto-jdbc/resources"]
        Copied files in 2 directories in 3 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/presto-jdbc/src" "/home/cal/metabase/modules/drivers/presto-jdbc/resources"] to /home/cal/metabase/modules/drivers/presto-jdbc/target/jar
        Create directory /home/cal/metabase/modules/drivers/presto-jdbc/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/presto-jdbc/target/jar already exists.
        Compiling namespaces [metabase.driver.presto-jdbc]
        Compiled 1 namespace(s) in 350 ms.
      Write :presto-jdbc :oss uberjar -> /home/cal/metabase/resources/modules/presto-jdbc.metabase-driver.jar
        Determine which dependencies to include
          Driver has parent drivers #{:sql-jdbc}
          INCLUDE com.facebook.presto/presto-jdbc
          SKIP    org.clojure/clojure (provided by metabase-core)
          SKIP    org.clojure/core.specs.alpha (provided by metabase-core)
          SKIP    org.clojure/spec.alpha (provided by metabase-core)
Building uber jar: /home/cal/metabase/resources/modules/presto-jdbc.metabase-driver.jar
        Created uberjar in 1162 ms.
      Built :presto-jdbc driver in 1526 ms.
      Verify :presto-jdbc driver
        Check /home/cal/metabase/resources/modules/presto-jdbc.metabase-driver.jar contains init class file metabase/driver/presto_jdbc__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/presto-jdbc.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/presto-jdbc.metabase-driver.jar does not contain Clojure core classes
        :presto-jdbc driver verification successful.
    Build driver :sqlserver (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/sqlserver/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/sqlserver/target/jar.
        Delete /home/cal/metabase/resources/modules/sqlserver.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/sqlserver.metabase-driver.jar.
      Copy :sqlserver source files
        Copying files in ["/home/cal/metabase/modules/drivers/sqlserver/src" "/home/cal/metabase/modules/drivers/sqlserver/resources"]
        Copied files in 2 directories in 4 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/sqlserver/src" "/home/cal/metabase/modules/drivers/sqlserver/resources"] to /home/cal/metabase/modules/drivers/sqlserver/target/jar
        Create directory /home/cal/metabase/modules/drivers/sqlserver/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/sqlserver/target/jar already exists.
        Compiling namespaces [metabase.driver.sqlserver]
        Compiled 1 namespace(s) in 333 ms.
      Write :sqlserver :oss uberjar -> /home/cal/metabase/resources/modules/sqlserver.metabase-driver.jar
        Determine which dependencies to include
          INCLUDE com.microsoft.sqlserver/mssql-jdbc
          SKIP    org.clojure/clojure (provided by metabase-core)
          SKIP    org.clojure/core.specs.alpha (provided by metabase-core)
          SKIP    org.clojure/spec.alpha (provided by metabase-core)
Building uber jar: /home/cal/metabase/resources/modules/sqlserver.metabase-driver.jar
        Created uberjar in 187 ms.
      Built :sqlserver driver in 536 ms.
      Verify :sqlserver driver
        Check /home/cal/metabase/resources/modules/sqlserver.metabase-driver.jar contains init class file metabase/driver/sqlserver__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/sqlserver.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/sqlserver.metabase-driver.jar does not contain Clojure core classes
        :sqlserver driver verification successful.
    Build driver :athena (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/athena/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/athena/target/jar.
        Delete /home/cal/metabase/resources/modules/athena.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/athena.metabase-driver.jar.
      Copy :athena source files
        Copying files in ["/home/cal/metabase/modules/drivers/athena/src" "/home/cal/metabase/modules/drivers/athena/resources"]
        Copied files in 2 directories in 20 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/athena/src" "/home/cal/metabase/modules/drivers/athena/resources"] to /home/cal/metabase/modules/drivers/athena/target/jar
        Create directory /home/cal/metabase/modules/drivers/athena/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/athena/target/jar already exists.
        Compiling namespaces [metabase.driver.athena.hive-parser metabase.driver.athena.schema-parser metabase.driver.athena]
        Compiled 3 namespace(s) in 269 ms.
      Write :athena :oss uberjar -> /home/cal/metabase/resources/modules/athena.metabase-driver.jar
        Determine which dependencies to include
          INCLUDE com.amazonaws/aws-java-sdk-core
          SKIP    com.fasterxml.jackson.core/jackson-annotations (provided by metabase-core)
          SKIP    com.fasterxml.jackson.core/jackson-core (provided by metabase-core)
          SKIP    com.fasterxml.jackson.core/jackson-databind (provided by metabase-core)
          SKIP    com.fasterxml.jackson.dataformat/jackson-dataformat-cbor (provided by metabase-core)
          INCLUDE com.metabase/athena-jdbc
          SKIP    commons-codec/commons-codec (provided by metabase-core)
          SKIP    commons-logging/commons-logging (provided by metabase-core)
          SKIP    joda-time/joda-time (provided by metabase-core)
          SKIP    org.apache.httpcomponents/httpclient (provided by metabase-core)
          SKIP    org.apache.httpcomponents/httpcore (provided by metabase-core)
          SKIP    org.clojure/clojure (provided by metabase-core)
          SKIP    org.clojure/core.specs.alpha (provided by metabase-core)
          SKIP    org.clojure/spec.alpha (provided by metabase-core)
          INCLUDE software.amazon.ion/ion-java
Building uber jar: /home/cal/metabase/resources/modules/athena.metabase-driver.jar
        Created uberjar in 3257 ms.
      Built :athena driver in 3557 ms.
      Verify :athena driver
        Check /home/cal/metabase/resources/modules/athena.metabase-driver.jar contains init class file metabase/driver/athena__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/athena.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/athena.metabase-driver.jar does not contain Clojure core classes
        :athena driver verification successful.
    Build driver :redshift (edition = :oss, options = nil)
      Clean
        Delete /home/cal/metabase/modules/drivers/redshift/target/jar if exists
          Deleted /home/cal/metabase/modules/drivers/redshift/target/jar.
        Delete /home/cal/metabase/resources/modules/redshift.metabase-driver.jar if exists
          Deleted /home/cal/metabase/resources/modules/redshift.metabase-driver.jar.
      Copy :redshift source files
        Copying files in ["/home/cal/metabase/modules/drivers/redshift/src" "/home/cal/metabase/modules/drivers/redshift/resources"]
        Copied files in 2 directories in 8 ms.
      Compile clojure source files
        Compiling Clojure source files in ["/home/cal/metabase/modules/drivers/redshift/src" "/home/cal/metabase/modules/drivers/redshift/resources"] to /home/cal/metabase/modules/drivers/redshift/target/jar
        Create directory /home/cal/metabase/modules/drivers/redshift/target/jar if it does not exist
          /home/cal/metabase/modules/drivers/redshift/target/jar already exists.
        Compiling namespaces [metabase.driver.redshift]
        Compiled 1 namespace(s) in 1350 ms.
      Write :redshift :oss uberjar -> /home/cal/metabase/resources/modules/redshift.metabase-driver.jar
        Determine which dependencies to include
          INCLUDE com.amazon.redshift/redshift-jdbc42
          SKIP    org.clojure/clojure (provided by metabase-core)
          SKIP    org.clojure/core.specs.alpha (provided by metabase-core)
          SKIP    org.clojure/spec.alpha (provided by metabase-core)
Building uber jar: /home/cal/metabase/resources/modules/redshift.metabase-driver.jar
        Created uberjar in 123 ms.
      Built :redshift driver in 1486 ms.
      Verify :redshift driver
        Check /home/cal/metabase/resources/modules/redshift.metabase-driver.jar contains init class file metabase/driver/redshift__init.class
          Driver init class file found.
        Check /home/cal/metabase/resources/modules/redshift.metabase-driver.jar contains metabase-plugin.yaml
          Plugin manifest found; validating it
          Plugin manifest passed spec validation
        Check /home/cal/metabase/resources/modules/redshift.metabase-driver.jar does not contain Clojure core classes
        :redshift driver verification successful.
    Successfully built all drivers.
  Delete /home/cal/metabase/target/uberjar/metabase.jar if exists
    Deleted /home/cal/metabase/target/uberjar/metabase.jar.
  Build uberjar with profile :oss
    Build :oss uberjar
      Clean
        Delete /home/cal/metabase/target/classes
        Delete /home/cal/metabase/target/uberjar/metabase.jar
      Compile Clojure source files
        Compiling Clojure files in ("src" "resources")
        Determine compilation order for Metabase files
operator.clj:172 recur arg for primitive local: sum is not matching primitive, had: Object, needed: long
Auto-boxing loop arg: sum
2024-01-03 08:09:53,286 WARN db.env :: WARNING: Using Metabase with an H2 application database is not recommended for production deployments. For production deployments, we highly recommend using Postgres, MySQL, or MariaDB instead. If you decide to continue to use H2, please be sure to back up the database file regularly. For more information, see https://metabase.com/docs/latest/operations-guide/migrating-from-h2.html
Reflection warning, clojurewerkz/quartzite/triggers.clj:85:6 - call to method forJob on org.quartz.TriggerBuilder can't be resolved (argument types: unknown).
Reflection warning, clojurewerkz/quartzite/scheduler.clj:254:3 - call to method checkExists on org.quartz.Scheduler can't be resolved (argument types: unknown).
2024-01-03 08:10:34,765 INFO metabase.core ::
Metabase vUNKNOWN (7296b12)

Copyright © 2024 Metabase, Inc.

Metabase Enterprise Edition extensions are PRESENT.

Usage of Metabase Enterprise Edition features are subject to the Metabase Commercial License. See https://www.metabase.com/license/commercial/ for details.
        Finished compilation in 72.5 seconds.
      Copy resources
        Copy resources
      Create uberjar
Building uber jar: /home/cal/metabase/target/uberjar/metabase.jar
        Created uberjar in 30.2 seconds.
      Update META-INF/MANIFEST.MF
      Built target/uberjar/metabase.jar in 174.9 seconds.
    Uberjar built successfully.
  All build steps finished.
```