FROM geonetwork:4.4.13

# Greek translations are added here
COPY catalog/locales/el* /opt/geonetwork/catalog/locales/
COPY catalog/js/CatController.js /opt/geonetwork/catalog/js/
COPY WEB-INF/config-spring-geonetwork.xml /opt/geonetwork/WEB-INF/
COPY WEB-INF/loc-gre-default.sql /opt/geonetwork/WEB-INF/classes/setup/sql/data/

# RUN rm -f /opt/geonetwork/WEB-INF/prebuilt/wro4j-cache.mv.db