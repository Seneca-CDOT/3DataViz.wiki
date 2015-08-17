# Creating new visualization template - Preperation

In order to create new template other than default templates such as Regional, Location, and Relationship templates, you will need to create or modify files in a proper manner.

Following document tells you how to create a new template step by step with a example template.

## 1. Create required file and add configuration.

This time I am going to create a template called **PointCloud** which represents point cloud particles in x y z fields.
First of all, you will need to create the file called ```PointCloudLayer.js``` and locate it in ```/Views/Layers``` directory. This files contains most of logics of new visualization template.

If the template is new type of visualization( other than a Globe ), it is also good to create base class for the new type of visualization. This time, I will create ```BasePointCloudView.js``` and locates it in ```/Views/BaseClasses```.
And ```PointCloudLayer.js``` will inherit ```BasePointCloudView.js```.

After creates these files, you will need to add come configuration to ```Application.js```.

First of all, you need to add a template name in the block at line 97. Each key is the name used in the application, the value of the key is the name displayed in application.
```
map: {
	countries: 'regional',
	points: 'location',
	graph: 'relationship',
	pointcloud: 'pointcloud' // New
 },
```

Also, you need to add a pointcloud object, which includes its filename, and attributes that template will use.
Point cloud will be able to visualize  ```x``` ```y``` ```z``` and  ```value```  ```category```  as an option. So it will look like below.
```
pointcloud: {
    url: ['Views/Layers/PointCloudLayer.js'],
      attributes: {
        default: ['x','y','z','value','category'],
        optional: ['value','category']
      },
    filters: [],
    decorator: ''
}
```

## 2. Add a screenshot.
Later, you need to take a screenshot and put the image in ```/Assets/images/templates/pointcloud.png``` so that the image will appear in the process of visualization. The file name should be the same with the name in the map configuration which you added earlier.

## 3. add configuration in RootGlobeView.

In RootGlobeView, there is a switch statement where it chooses layers as root view. You need to add new **pointcloud** here as well.

Add the statement below in ```Views/BaseClasses/RootGlobeView.js```;
```
case "pointcloud":
	{
		rootGlobeViewClass = 'PointCloudLayer';
		break;
	}
```

## 4. Add transformer class.

Transformer's role is to receive data form parser and create data objects for visualization. Each layer will have different Transformer class, thus, you will need to new Transformer class too.

First of all, you will add **PointCloudTransformer** class in ```DataProcessor/TransformerFactory.js```. You can copy other Transformer and create new one for this time.
```
Application.DataProcessor.PointCloudTransformer = (function(){
  ...
});
```

After that, you need to add the PointCloudTransformer in the swtich statement which is located at the top of the same file so that application will understand which transformer to use.

```
case "pointcloudVisualTransformer":
    console.log("pointcloudVisualTransformer");
    TransformerClass = Application.DataProcessor.PointCloudTransformer;
    break;
```

Also, you need to add another switch statement in ```DataProcessor/DataProcessor.js```

```
case "pointcloud":
        options.transformerType = "pointcloudVisualTransformer";
        break;
```

## 5. Create new template.

Now you have created all required file, so only you need to do is to implement your visualization on a template.
