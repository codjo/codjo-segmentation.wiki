## Point d'aspect

* ```segmentation.pre``` \- point d'aspect englobant le ```sendAudit``` pour les audits de type ```PRE```.<br/> 
  * Aucun argument
* ```segmentation.post``` \- point d'aspect englobant le ```sendAudit``` pour les audits de type ```POST```.<br/>
  * Aucun argument

<u>Exemple</u>
```xml
<join-point call="before" point="segmentation.post"/>
```

## Classe utilitaire

* ```SegmentationAspectContext``` : Cette classe englobe l'```AspectContext``` pour y rajouter les propriétés "connection", "arguments", "audit", et "requestId".

<u>Exemple</u>
```
public void run(AspectContext aspectContext) throws AspectException {
   SegmentationAspectContext context = new SegmentationAspectContext(aspectContext);
   [[...]]
   Connection connection = context.getConnection();
   Arguments arguments = context.getArguments();
   JobAudit audit = context.getAudit();
   String requestId = context.getRequestId();
   [[...]]
}
```