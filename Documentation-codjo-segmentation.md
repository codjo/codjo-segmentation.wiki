# Présentation

La segmentation est le classement hiérarchique d'objets par ensembles reposant sur des caractéristiques communes :

![Alt attribute text Here](attachments/segmentation01.png)

# Mise en place

La librairie de segmentation comporte deux plugins à installer coté client et serveur.

## Dependences datagen

Ajouter comme dependence dans ```datagen/pom.xml``` (sinon pas de table PM_SOURCE_SYSTEM)
```xml
<include>
    <groupId>com.agf.control</groupId>
    <artifactId>codjo-control-server</artifactId>
    <classifier>datagen</classifier>
</include>
```


## Installation côté serveur

Dans la classe server main de votre application, ajouter le plugin ```SegmentationServerPlugin```, ainsi que les plugins dont il dépend :
```java
    AgentServer server = new AgentServer();
    ...
    server.addPlugin(MadServerPlugin.class);
    ...
    server.addPlugin(SegmentationServerPlugin.class);
    ...
    // définit la taille de la période de temps à 1 minute
    segmentation.getConfiguration().setTimeWindowValue(60);
    segmentation.getConfiguration().setTimeWindowUnit(TimeUnit.SECONDS);
    ...
    // change le nombre maximum d'agents
    segmentation.getConfiguration().setMaxAnalyzerAgents(2);
    segmentation.getConfiguration().setMaxDeleteAgents(3);
    segmentation.getConfiguration().setMaxPaginatorAgents(3);
    segmentation.getConfiguration().setMaxCalculatorAgents(12);
    ...
```

Par défaut, toutes les erreurs sont tracées. Il faut utiliser les méthodes ```setTimeWindowValue``` et ```setTimeWindowUnit``` pour modifier la période de temps pendant laquelle une erreur n'est reportée qu'une seule fois dans une session.

Les quatre dernières lignes paramètrent le nombres d'agents maximum pour chaque tranche du segmentation.


## Installation côté gui

Dans la classe gui main, ajouter le plugin ```SegmentationGuiPlugin```, ainsi que les plugins dont il dépend :
```java
    GuiClient guiClient = new GuiClient();
    ...
    guiClient.addPlugin(MadConnectionPlugin.class);
    guiClient.addPlugin(MadGuiPlugin.class);
    ...
    guiClient.addPlugin(SegmentationGuiPlugin.class);
    ...
    guiClient.addPlugin(GabiGuiPlugin.class);
```


## La configuration SQL

La définition des opérations effectuées lors de la segmentation se fait dans le fichier ```segmentation-configs.xml``` placé dans le dossier ```META-INF``` du module serveur.

## Configuration ```segmentations-configs.xml```

Ce fichier contient toutes les tables sources et cibles utilisées comme données par le moteur de segmentation.

Ce fichier est composé des balises 'family', qui permettent de déclarer la table source de données à segmenter et la table résultat de la segmentation. Il contient la définition des différentes expressions sql utilisables par le moteur (where, delete, jointure), ainsi que les champs utilisables dans l'écran de paramétrage. Il contient aussi les fonctions qui peuvent être utilisées pour definir les différentes poches.

#### &lt;family&gt;

La balise &lt;family&gt; contient les attributs suivant :
* id - nom de famille
* root - table source
* destination - table de resultats

#### &lt;arguments&gt;

La balise &lt;arguments&gt; contient une liste de champs utilisés comme paramètre dans les where clause de sélection des données et de rafraichissement de la table des résultats de la segmentation.

Chacun de ces paramètres est défini à l'aide de la balise <name> (voir l'exemple ci-dessous).

#### &lt;functions&gt;

La balise &lt;functions&gt; permet l'affichage des variables definies dans la lib comme champs de calcul pour les formules des poches.

#### &lt;delete-config&gt;

La balise &lt;delete-config&gt; définit la requête pour supprimer des données dans la table de resultats avant de lancer la segmentation. La balise &lt;join-key&gt; (voir ci-dessous) peut être utilisée si nécessaire.

#### &lt;select-config&gt;

La balise &lt;select-config&gt; definit la requête utilisée par la moteur de segmentation pour récupérer les données sources. La balise &lt;join-key&gt; (voir ci-dessous) peut être utilisée si nécessaire.

#### &lt;where-clause&gt;

La balise &lt;where-clause&gt; contient les conditions de sélection pour les requêtes du &lt;select-config&gt; et &lt;delete-config&gt;.

#### &lt;join-key&gt; et &lt;part&gt;

La balise est utilisée pour prendre en compte des tables supplémentaires dans les requêtes du &lt;select-config&gt; et du &lt;delete-config&gt;
* left - nom de la table du côté gauche de la jointure
* type - type de jointure : left ou inner
* right - nom de la table du côté droit de la jointure

Les colonnes prises en comptes dans la jointures sont spécifiées par la balise &lt;part&gt;
* left - nom de la colonne du côté gauche de la jointure
* operator - operateur pour la jointure
* right - nom de la colonne du côté droit de la jointure

#### &lt;result-config&gt;

La balise &lt;result-config&gt; permet la sélection des données de résultat de la segmentation.

Sa construction est similaire à celle de la balise &lt;select-config&gt; avec la liste des colonnes à afficher.

#### &lt;column&gt;

La balise &lt;column&gt; permet de spécifier une colonne à afficher dans la liste des résultats. Les attributs label (libellé de la colonne affichée), value (nom du champ associé) et table (table d'appartenance du champ concerné) sont indispensables.

#### &lt;requetor&gt;

La balise &lt;requetor&gt; (facultative) permet la génération automatique d'un filtre requeteur dans l'écran d'affichage des résultats (Voir exemple ci-dessous. "allSleeveSecurity" désigne le nom d'un handler-requetor défini sur la table de résultat AP_SLEEVE_SECURITY).
```xml
    <result-config>
        <requetor>allSleeveSecurity</requetor>
        <where-clause><![CDATA[
            (AP_SLEEVE_SECURITY.ANOMALY=$anomaly$ or $anomaly$ =-1)
            and AP_SLEEVE_SECURITY.CLASSIFICATION_ID = $segmentationId$
        ]]></where-clause>

        <column label="Axe" value="CLASSIFICATION_ID" table="AP_SLEEVE_SECURITY"/>
        <column label="Poche" value="SLEEVE_CODE" table="AP_SLEEVE_SECURITY"/>
        <column label="Anomalie" value="ANOMALY" table="AP_SLEEVE_SECURITY"/>
        <column label="Journal d'anomalie" value="ANOMALY_LOG" table="AP_SLEEVE_SECURITY"/>
        <column label="Date de création" value="CREATION_DATETIME" table="AP_SLEEVE_SECURITY"/>
    </result-config>
```
L'utilisation simultanée de la balise &lt;requetor&gt; et de tables liées (balise &lt;join-key&gt;) dans le bloc &lt;result-config&gt; est désormais **possible**.

#### &lt;gui&gt;

##### &lt;variables&gt;

La balise &lt;variables&gt; listent les variables disponibles.

##### &lt;variable&gt;

La balise &lt;variable&gt; permet d'utiliser les champs calculés définis dans la lib.
* name
* label
* comment
* sqlType

##### &lt;filters&gt;

La balise &lt;filters&gt; listent les champs qui sont pas disponibles dans la GUI

##### &lt;filter&gt;

la balise &lt;filter&gt; décrit le champ indisponible dans le GUI à l'aide des attributs suivant :
* table
* column

## Les écrans

La lib fournit 3 écrans dont les fonctionnalités peuvent être paramétrées :
* écrans de paramétrage,
* wizard de lancement,
* affichage des résultats.

Le paramétrage se fait à l'aide d'un plugin applicatif :
```java
    public RosesGuiPlugin(SegmentationGuiPlugin plugin) {
        plugin.getConfiguration().setClassificationPreferenceId("ClassificationList");
        plugin.getConfiguration().setWizardCustomizer(new ClassificationWizardCustomizer());
        plugin.getConfiguration()....
    }
```

Ce plugin applicatif doit être ajouté comme tout plugin dans le gui main : ```guiClient.addPlugin(RosesGuiPlugin.class);```

### Ecrans de paramétrage

L'accès à cette fonction se fait grâce à une action à ajouter au menu.xml de l'application :
```xml
<menu plugin="com.agf.segmentation.gui.plugin.SegmentationGuiPlugin" actionId="ClassificationSettingsAction"/>
```

Il y a trois écrans de paramétrage :
* La liste des axes
* l'écran de détail des axes et d'édition des poches
* l'écran d'édition des formules des poches.

#### Liste des axes

La liste des axes avec les colonnes suivantes est affichée :
* classificationId
* classificationName
* classificationType

### Wizard de lancement

Cette fonction correspond à l'action suivante à ajouter au menu.xml :
```xml
<menu plugin="com.agf.segmentation.gui.plugin.SegmentationGuiPlugin" actionId="ClassificationWizardAction"/>
```



# Extensions

Il est possible d'ajouter des champs et des ```handlers``` aux tables de la librairie à l'aide du fichier ```datagen```, de façon standard. Il est aussi possible d'étendre les ```triggers insert```, ```update``` et ```delete``` déjà existants dans la lib. Dans le cas d'un ```handler```, il faut le ré-écrire complètement; la génération automatique n'est pas implémentée.

Ces extensions sont specifiées dans le fichier XML du module datagen de l'application.

#### Comment ajouter un champs dans les tables du moteur ?

```xml
<add-field to="com.agf.segmentation.server.data.Classification">
    <field name="assetExceptionId" type="java.lang.Integer">
        <description>Id de l'exception</description>
        <sql type="integer"/>
    </field>
</add-field>
```

#### Comment ajouter un ```handler-sql``` ?

Pour ajouter un ```handler-sql``` à une table il faut spécifier un seul attribut dans la balise ```<add-handler-sql>``` : la classe associée à cette table dans le fichier ```datagen.xml```.

Cette balise contient une balise ```<handler-sql>``` pour chaque ```handler``` à ajouter.
```xml
<add-handler-sql to="com.agf.segmentation.server.data.Classification">
    <handler-sql id="selectAllClassifWithException" return-pk="true">
        <attributes>
            <name>classificationId</name>
            <name>assetExceptionLabel</name>
        </attributes>
        <query><![CDATA[
        select  c.CLASSIFICATION_ID, e.ASSET_EXCEPTION_LABEL
        from PM_CLASSIFICATION c
        left join PM_ASSET_EXCEPTION e
            on e.ASSET_EXCEPTION_ID = c.ASSET_EXCEPTION_ID
        ]]></query>
    </handler-sql>
</add-handler-sql>
```

#### Comment étendre un ```trigger``` ?

La librairie contient un trigger insert, update et delete sur les tables PM_CLASSIFICATION et PM_CLASSIFICATION_STRUCTURE. Chacun de ces triggers peut être surchargé si nécéssaire dans l'application à l'aide des balises &lt;append-to-trigger-delete&gt;, &lt;append-to-trigger-insert&gt; et &lt;append-to-trigger-update&gt; dans le fichier datagen. En particulier, il sera nécéssaire de surcharger le trigger insert sur PM_CLASSIFICATION_STRUCTURE pour gérer les colonnes supplémentaires.

Trois variables SQL sont disponibles pour cette extension :
* @CREATE_VARIABLES : indique s'il faut ou non insérer les variables supplémentaires
* @MAX_EXPRESSION_ID : plus grand id de PM_EXPRESSION. Insérer à partir de @MAX_EXPRESSION_ID+1
* @CLASSIFICATION_ID : id de l'axe qui a déclanché le trigger.

Les balises &lt;append-to-trigger-XXXXX&gt; contiennent un seul attribut qui correspond à la classe associée à une table dans le fichier ```datagen.xml``` comme ci-dessous :
```xml
<entity name="com.agf.segmentation.server.data.Classification" table="PM_CLASSIFICATION">
```

Pour étendre un trigger sur cette table on fait pareil :
```xml
<append-to-trigger-delete name="com.agf.segmentation.server.data.Classification">
    <sql><![CDATA[
    delete PM_ASSET_EXCEPTION_LIST
    from deleted d
    inner join PM_ASSET_EXCEPTION_SELECT sel
        on sel.ASSET_EXCEPTION_ID = d.ASSET_EXCEPTION_ID
    inner join PM_ASSET_EXCEPTION_LIST list
        on list.PORTFOLIO_CODE = sel.PORTFOLIO_CODE
        and list.SECURITY_ID = sel.SECURITY_ID
    where ASSET_LIST = '$' <u> convert(varchar, d.CLASSIFICATION_ID) </u> '$'
    ]]></sql>
</append-to-trigger-delete>
```

#### Comment personaliser les preferences ?

```SegmentationGuiPluginConfiguration``` contient les noms des préférences pour les wizards et la configuration côté client qui étendent celle de la lib.

Ce code permet de changer la preference par defaut utilisé par l'ecran de parametrage :
```java
segmentationGuiPlugin.getConfiguration().setClassificationWizardPreferenceId("ClassificationWizardList");
```

Il faut le declarer cette preference dans le fichier preferences.xml
```xml
    <!-- Sélection des axes pour wizard -->
    <preference id="ClassificationWizardList">
        <selectByPk>selectAllClassificationWithScopeYearById</selectByPk>
        <selectAll>selectAllClassificationWithScopeYear</selectAll>
        <column fieldName="classificationName" label="Axe" minSize="200"/>
        <column fieldName="scopeYear" label="Périmètre de calcul" minSize="40"/>
    </preference>
```

Et dans le cas où la nouvelle preference permet d'ajouter ou remplacer un handler déja existant dans la lib, il faut le definir dans le fichier ```segmentation.xml``` le code ci-dessous (SCOPE_YEAR est le champ ajouté):
```xml
    <handler-sql id="selectAllClassificationWithScopeYear" return-pk="true">
        <attributes>
            <name>classificationId</name>
            <name>classificationName</name>
            <name>classificationType</name>
            <name>scopeYear</name>
        </attributes>
        <query><![CDATA[
        select c.CLASSIFICATION_ID, c.CLASSIFICATION_NAME, c.CLASSIFICATION_TYPE, c.SCOPE_YEAR
        from PM_CLASSIFICATION c
        ]]></query>
    </handler-sql>
    <handler-sql id="selectAllClassificationWithScopeYearById">
        <attributes>
            <name>classificationId</name>
            <name>classificationName</name>
            <name>classificationType</name>
            <name>scopeYear</name>
        </attributes>
        <query><![CDATA[
        select c.CLASSIFICATION_ID, c.CLASSIFICATION_NAME, c.CLASSIFICATION_TYPE, c.SCOPE_YEAR 
        from PM_CLASSIFICATION c 
        where c.CLASSIFICATION_ID = ?
        ]]></query>
        <arg>classificationId</arg>
    </handler-sql>
```

#### Comment étendre les écrans de configuration, de lancement, de visualisation ?

Les classes ```SegmentationSettingsCustomizer```, ```SegmentationWizardCustomizer``` et ```SegmentationResultCustomizer``` permettent d'ajouter des composants et des fonctionalités respectivement dans l'écran de configuration, de lancement, et de visualisation des résultats.

##### SegmentationSettingsCustomizer

```SegmentationSettingsCustomizer``` utilise les deux méthodes suivantes sur la classe ```ClassificationStructureLogic``` :
```java
addClassificationExtensionField(String libelle, String nomDuChamp, JComponent composant)

addSleeveExtensionfield(String libelle, String nomDuChamp, JComponent composant)
```

Pour chaque champ ajouté dans les poches avec ```addSleeveExtensionfield()``` dans l'implémentation de la méthode ```doPostDataSourceInit()```, il faut faire appel a la méthode ```addAdditionalAxisSleevesColumn(String nomDuChamp)``` dans l'implémentation de la méthode ```doPreDataSourceInit()``` afin de vérifier que ce nouveau champ est bien dans le ```datasource```.

La lib exécute ```datasource.load()``` entre les deux méthodes ```doPreDataSourceInit()``` et ```doPostDataSourceInit()```

##### SegmentationWizardCustomizer

Celle-ci utilise une seule méthode ```customizeWindow()``` :
```java
public void customizeWindow(ClassificationWizardWindow wizardWindow) {
    periodField.setName("period");
    wizardWindow.addCustomField("Période :", periodField,
                                new PeriodComponentValidator(),
                                new PeriodSegmentationJobRequestFiller());
}

private class PeriodSegmentationJobRequestFiller implements ClassificationWizardWindow.SegmentationJobRequestFiller {
    public void fillRequest(Map mapParameters) {
        mapParameters.put("period", periodField.getText().trim());
    }
}

private class PeriodComponentValidator implements ClassificationWizardWindow.ComponentValidator {
    public boolean isComponentValid() {
        return periodField.isValid();
    }
}
```

Pour chaque champ ajouté, il faut créer deux classes correspondantes :
* ```PeriodSegmentationJobRequestFiller``` - afin d'ajouter dans une map passée en paramètre son nom et sa valeur
* ```PeriodComponentValidator``` - afin de valider son contenu

##### SegmentationResultCustomizer

Celle-ci utilise une seule méthode ```customizeWindow()```, il est impératif de faire appel à la méthode ```addGoButton()``` autrement les filtres sont inactifs :
```java
public class ClassificationResultCustomizer implements SegmentationResultCustomizer {
   public void customizeWindow(SegmentationResultWindowLogic resultWindowLogic) {
        TextField textField = new TextField();
        textField.setColumns(15);
        textField.setMaxTextLength(15);
        textField.setName("photoFilter");
        resultWindowLogic.addCustomFilterField("Photo", "photo", textField);
        resultWindowLogic.addGoButton();
    }
}
```

---- 
# Exemple Complet

```xml
    <!-- Une famille de la codification titre -->
    <family id="TITRE" root="AP_SECURITY" destination="AP_SLEEVE_SECURITY">

        <arguments>
            <name>period</name>
            <name>segmentations</name>
        </arguments>

        <functions>
            <holder>com.agf.roses.server.segmentation.common.functions.DateFunctions</holder>
        </functions>

        <delete-config>
            <where-clause>AP_OUTSTAND.PERIOD = '$period$' 
                    and AP_OUTSTAND.QUANTITY_STATUS = 'Definitif' 
                    and CLASSIFICATION_ID = $segmentationId$</where-clause>
            <join-key left="AP_OUTSTAND" type="left" right="AP_SLEEVE_SECURITY">
                <part left="PERIOD" operator="=" right="PERIOD"/>
                <part left="SECURITY_ID" operator="=" right="SECURITY_ID"/>
            </join-key>
        </delete-config>

        <select-config>
            <where-clause>AP_SECURITY.PERIOD='$period$'</where-clause>
            <join-key left="AP_SECURITY" type="left" right="AP_SECURITY_INTERNAL_FUND">
                <part left="PERIOD" operator="=" right="PERIOD"/>
                <part left="SECURITY_ID" operator="=" right="SECURITY_ID"/>
            </join-key>
            <join-key left="AP_SECURITY" type="left" right="AP_SECURITY_EXTERNAL_FUND">
                <part left="PERIOD" operator="=" right="PERIOD"/>
                <part left="SECURITY_ID" operator="=" right="SECURITY_ID"/>
            </join-key>
            <join-key left="AP_SECURITY" type="inner" right="REF_STOCK_MARKET">
                <part left="STOCK_MARKET" operator="=" right="STOCK_MARKET"/>
            </join-key>
        </select-config>
        
        <result-config>
            <where-clause>(AP_SLEEVE_SECURITY.ANOMALY=$anomaly$ or $anomaly$ =-1)
                      and AP_SLEEVE_SECURITY.CLASSIFICATION_ID = $segmentationId$
            </where-clause>
            <column label="Axe" value="CLASSIFICATION_ID" table="AP_SLEEVE_ACTION"/>
            <column label="Poche" value="SLEEVE_CODE" table="AP_SLEEVE_ACTION"/>
            <column label="Anomalie" value="ANOMALY"  table="AP_SLEEVE_ACTION"/>
            <column label="Journal d'anomalie" value="ANOMALY_LOG"  table="AP_SLEEVE_ACTION"/>
            <column label="Date de création" value="CREATION_DATETIME"  table="AP_SLEEVE_ACTION"/>
        </result-config>
        
        <gui>
            <variables>
                <variable name="VAR_AP_SECURITY_ANY$AMF_DISSOLUTION_DATE" label="Date de cloture" sqlType="datetime"
                          comment="Date de cloture non nulle ramenée par la jointure"/>
                <variable name="VAR_AP_SECURITY_ANY$MGT_COMPANY_CODE" label="Societe de gestion" sqlType="varchar"
                          comment="Societe de gestion non nulle ramenée par la jointure"/>
                <variable name="VAR_AP_SECURITY_ANY$FINANCIAL_MANAGER_CODE" label="Gestionnaire financier" sqlType="varchar"
                          comment="Gestionnaire financier non null ramenée par la jointure"/>
            </variables>

            <!--
            	Dans cette section, on précise quelles colonnes ne doivent pas apparaître dans l'éditeur
            	d'expressions.
            -->
            <filters>
                <!-- filtres liés aux variables -->
                <filter table="AP_SECURITY_INTERNAL_FUND" column="AMF_DISSOLUTION_DATE"/>
                <filter table="AP_SECURITY_EXTERNAL_FUND" column="AMF_DISSOLUTION_DATE"/>
                <filter table="AP_SECURITY_INTERNAL_FUND" column="MGT_COMPANY_CODE"/>
                <filter table="AP_SECURITY_EXTERNAL_FUND" column="MGT_COMPANY_CODE"/>
                <filter table="AP_SECURITY_INTERNAL_FUND" column="FINANCIAL_MANAGER_CODE"/>
                <filter table="AP_SECURITY_EXTERNAL_FUND" column="FINANCIAL_MANAGER_CODE"/>
                <!-- filtres sur AP_SECURITY_INTERNAL_FUND : champs de jointure + audit -->
                <filter table="AP_SECURITY_INTERNAL_FUND" column="PERIOD"/>
                <filter table="AP_SECURITY_EXTERNAL_FUND" column="SECURITY_ID"/>
                <filter table="AP_SECURITY_INTERNAL_FUND" column="CREATION_BY"/>
                <filter table="AP_SECURITY_INTERNAL_FUND" column="UPDATE_BY"/>
                <filter table="AP_SECURITY_INTERNAL_FUND" column="CREATION_DATETIME"/>
                <filter table="AP_SECURITY_INTERNAL_FUND" column="UPDATE_DATETIME"/>
                <filter table="AP_SECURITY_INTERNAL_FUND" column="COMMENT"/>
                <!-- filtres sur AP_SECURITY_EXTERNAL_FUND : champs de jointure + audit -->
                <filter table="AP_SECURITY_EXTERNAL_FUND" column="PERIOD"/>
                <filter table="AP_SECURITY_EXTERNAL_FUND" column="SECURITY_ID"/>
                <filter table="AP_SECURITY_EXTERNAL_FUND" column="CREATION_BY"/>
                <filter table="AP_SECURITY_EXTERNAL_FUND" column="UPDATE_BY"/>
                <filter table="AP_SECURITY_EXTERNAL_FUND" column="CREATION_DATETIME"/>
                <filter table="AP_SECURITY_EXTERNAL_FUND" column="UPDATE_DATETIME"/>
                <filter table="AP_SECURITY_EXTERNAL_FUND" column="COMMENT"/>
                <!-- filtres sur AP_SECURITY : champs audit -->
                <filter table="AP_SECURITY" column="CREATION_BY"/>
                <filter table="AP_SECURITY" column="UPDATE_BY"/>
                <filter table="AP_SECURITY" column="CREATION_DATETIME"/>
                <filter table="AP_SECURITY" column="UPDATE_DATETIME"/>
                <filter table="AP_SECURITY" column="COMMENT"/>
                <!-- filtres sur REF_STOCK_MARKET : champs de jointure -->
                <filter table="REF_STOCK_MARKET" column="STOCK_MARKET"/>
            </filters>
        </gui>
    </family>
```
