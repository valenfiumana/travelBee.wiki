## 📝 Documentación del proyecto ##
#### Base de datos
<div>
  <img src="https://travel-bee-images.s3.us-east-2.amazonaws.com/brand/tablaDatos.png" width="600" alt="Database" />
</div>

- [Script para cargar base de datos](https://drive.google.com/drive/u/0/folders/1fGEx8DS-h-m-PeRstLN4OUsRC_Cs7Yjf) <br/>
#### API
[Documentación en Swagger](http://ec2-18-118-16-134.us-east-2.compute.amazonaws.com:8080/travel-bee/swagger-ui/index.html)
#### Testing y calidad
[Link informe final](https://drive.google.com/drive/u/0/folders/1fGEx8DS-h-m-PeRstLN4OUsRC_Cs7Yjf) <br/> <br/>
Instrucciones Newman <br/>
- Descargar [Postman collection JSON](https://drive.google.com/file/d/1gOuPi_T1Wx27-6zJVebu18jxdFHLDcyl/view?usp=sharing) <br/>
- Descargar [Postman global variables](https://drive.google.com/file/d/1tWLUYq2QuVkZzpPxKUUQcTYeAlMZMjro/view?usp=sharing) <br/>
``` shell
# Instalación de Newman
$ npm install -g newman
$ newman --version
# Ejecución de tests
$ newman run API-TEST-TB.postman_collection.json -g workspace.postman_globals.json
# Reporte html
$ newman run API-TEST-TB.postman_collection.json -g workspace.postman_globals.json -r htmlextra
```