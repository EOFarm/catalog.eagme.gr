FROM geonetwork:4.4.13

# Greek translations are added here
COPY catalog/locales/el* /opt/geonetwork/catalog/locales/
COPY catalog/js/CatController.js /opt/geonetwork/catalog/js/

RUN rm -f /opt/geonetwork/WEB-INF/prebuilt/wro4j-cache.mv.db