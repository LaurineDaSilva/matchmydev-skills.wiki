# CORS: Cross Origin Resource Sharing

=> Requêtes cors effectuées par les navigateurs.

![image](https://user-images.githubusercontent.com/88188227/217075580-a9a0dcba-b2a1-4ddb-a497-931c1f41151a.png)

ATTENTION: il s'agit d'un concept de sécurité mais cela ne sécurise en rien l'url d'intrusions.

1. Création d'un package Configuration
2. Création d'une classe WebConfig (Config: convention mais possible WebConfiguration) et implémenter WebMvcConfigurer
3. Création d'une méthode addCorsMappings() et ajout annotation @Configuration

* methods = 5 verbes Rest
* patterns =  /**
* origin(s)

liens: https://www.baeldung.com/spring-cors



