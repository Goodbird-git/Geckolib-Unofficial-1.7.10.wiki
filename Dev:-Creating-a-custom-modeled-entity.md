# Creating a custom modeled entity
## In order to create a custom modeled entity you need to
1) Have some resource files
 - Model file
 - Animation file
 - Texture file
2) Create several classes
 - Entity class
 - Model class
 - Renderer class
3) Register an entity, renderer and link an renderer to the entity
## Resources
Let's start from the resource files. In order to create those, you need to use BlockBench app (or [web app](https://web.blockbench.net/)).  
In order to work with geckolib animated models and export them properly into your mod, you need to install a special plugin called Geckolib Animation Utils   
![image](https://github.com/Goodbird-git/Geckolib-Unofficial-1.7.10/assets/80464896/74ad1053-8633-4903-96f4-4b2ad87d9adb)  
Then you need to create your model and animate it. In this wiki I'll not explain how to do that, since there are already a lot of guides that will explain you how to do that. For example, here is a [playlist](https://www.youtube.com/playlist?list=PL9nKO8l3c9MMSHujlY_fz-g7BnwDcmxAH) with some useful videos on this topic.  
When the blockbench model is created, you need to split it into three files. 
### Model file
The first one is the model file. In order to create it, you need to press Export Geckolib Model button:  
![image](https://github.com/Goodbird-git/Geckolib-Unofficial-1.7.10/assets/80464896/ab0dd688-fbf6-47f2-8a4f-304b8d13047a)  
### Animation file
The second one is the animation file. While creating and animating your model, you should have already created this file. But if you don't know where it is located, you can press Show in file explorer button and it will show you this file:  
![image](https://github.com/Goodbird-git/Geckolib-Unofficial-1.7.10/assets/80464896/bf8dd0c8-5cbc-43fe-9f8a-5794416d2de0)  
### Texture file
The third and the last resource file is the texture. You should also have already created this file. And again you can right click on the texture and press the Show in file explorer button so that it will tell you the location of your texture:  
![image](https://github.com/Goodbird-git/Geckolib-Unofficial-1.7.10/assets/80464896/ed329dce-bef3-45be-9756-a061afbe77fe)  
Now it's time to start forming your mod structure. Every mod contains **java** and **resources** folders. The first one is for the mod code, and the second is for the non-code resources. In this section we will prepare the resources folder. You need to create an **assets** folder in it. Then the assets folder in its turn should have a folder with the name of your **modid**. In my case I'm working right in the geckolib, so I'll use geckolib3 as my modid. But your mod should have it's own unique modid. From now I'll call this **resources root**. The resource root should contain three special folders. Those are **animations**, **geo** and **textures**. All of the animation files should be placed in the **animations** folder. All of the geckolib model files should be placed into the **geo** folder. And the textures folder is usually split into block, item, model and etc. I will place my model texture at the resources/assets/geckolib3/textures/model/entity folder.  
As an example I'm going to create a simple bat entity. So I have all of the files needed:  
![image](https://github.com/Goodbird-git/Geckolib-Unofficial-1.7.10/assets/80464896/26496f9f-9639-4c27-84b9-e4d0fe378f9b)  
![image](https://github.com/Goodbird-git/Geckolib-Unofficial-1.7.10/assets/80464896/28e7ca93-3996-43ba-b7b4-f40971a14412)  
![image](https://github.com/Goodbird-git/Geckolib-Unofficial-1.7.10/assets/80464896/9693cbd6-b085-4c18-b839-2a4e7ea409f8)
## Code
Now let's move on to the code part of our mod. When creating a mod, a modwriter usually creates three nested folders in the java folder. So the path will look like that: java/domain/username/modid. Modders often use the code of their country as a domain, or it can be just com or net. The username is just the username of the main creator of the mod. And the modid is the unique id of the mod you are writing. But since it is just an example and I'm working in the geckolib mod itself, I'll use java/software/bernie/example. I'll then refer to this folder as the **mod root**.  
After the creation of a mod root, we need to create to separate it into separate folders(packages) related to specific subjects. The first folder we will create is the **entity** folder. It will contain classes describing the entities our mod adds.   
### Entity
Now it's time to create a GeoExampleEntity class which will be located in the entity folder.  
*From now on, a lot of things will be explained as comments to the code in special code sections.*  
```java
package software.bernie.example.entity; //The package our class is located in

//Imports of the classes used in this class description
import net.minecraft.entity.EntityCreature;
import net.minecraft.entity.ai.EntityAIWatchClosest;
import net.minecraft.entity.player.EntityPlayer;
import net.minecraft.world.World;
import software.bernie.geckolib3.core.IAnimatable;
import software.bernie.geckolib3.core.IAnimationTickable;
import software.bernie.geckolib3.core.PlayState;
import software.bernie.geckolib3.core.builder.AnimationBuilder;
import software.bernie.geckolib3.core.controller.AnimationController;
import software.bernie.geckolib3.core.event.predicate.AnimationEvent;
import software.bernie.geckolib3.core.manager.AnimationData;
import software.bernie.geckolib3.core.manager.AnimationFactory;

//Our entity will be derived from the EntityCreature class, meaning that it will be a peaceful creature with some simple AI
//It will also implement IAnimatable and IAnimationTickable interfaces, which are required for something to have a geckolib animated model
public class GeoExampleEntity extends EntityCreature implements IAnimatable, IAnimationTickable {
        //We create a field for an animation factory - a special storage for all of the animation states for our entity
	private final AnimationFactory factory = new AnimationFactory(this);

        //The constructor of our class, requires a World instance and uses it for the call of super-constructor
	public GeoExampleEntity(World worldIn) {
		super(worldIn);
		this.ignoreFrustumCheck = true; //The entity will be rendered even if it's hitbox is not visible
                //Here we add an AI task for our entity to watch the closest player in the range of 8 blocks
		this.tasks.addTask(6, new EntityAIWatchClosest(this, EntityPlayer.class, 8.0F));
		this.setSize(5F, 5F); //the size of the entity hitbox
	}

        //This function is called a predicate. It is used to determine what animation should be played and whether it should play at all
        // based on the entity state, which is provided in the event argument
        private <E extends IAnimatable> PlayState predicate(AnimationEvent<E> event) {
        	//We set the controller to play the looping "animation.bat.fly" animation
        	event.getController().setAnimation(new AnimationBuilder().addAnimation("animation.bat.fly", true));
        	return PlayState.CONTINUE; //And we say that the animation should be played
        }

        //This function is used to register the animation controllers, which will play animations determined by the predicate given
	@Override
	public void registerControllers(AnimationData data) {
        	//Here we register a controller with name "controller", with predicate referenced as this::predicate
        	//And we set transition length to 50 ticks, meaning that when one animation ends, the model will transition
        	//To the beginning of the next animation smoothly during those 50 ticks. It can be set to 0 for immediate switch between animations
		data.addAnimationController(new AnimationController<>(this, "controller", 50, this::predicate));
	}

        //Here we add a getter-function so that geckolib could get the reference to the animation factory
	@Override
	public AnimationFactory getFactory() {
		return this.factory;
	}

        //This function should return the value of a timer which will increase every tick - the ticksExisted field fits very well for that
	@Override
	public int tickTimer() {
		return ticksExisted;
	}
}
```
### Model
Then let's create a **client** folder in our mod root. Here will be all of the client-side classes, such as models and renderers. Now in the client folder let's create separate folders for the models and for the renderers. Each of those folder is usually split into armor, entity, tile, item, etc...  
So now let's create a model class which will be located add modroot/client/model/entity and will be called ExampleEntityModel.  
```java
package software.bernie.example.client.model.entity; //The package our class is located in

//Imports of the classes used in this class description
import net.minecraft.util.ResourceLocation;
import software.bernie.example.entity.GeoExampleEntity;
import software.bernie.geckolib3.GeckoLib;
import software.bernie.geckolib3.core.event.predicate.AnimationEvent;
import software.bernie.geckolib3.core.processor.IBone;
import software.bernie.geckolib3.model.AnimatedTickingGeoModel;
import software.bernie.geckolib3.model.provider.data.EntityModelData;

//The model class is derived from the AnimatedTickingGeoModel with the template argument(<>) set to the previously made entity class
public class ExampleEntityModel extends AnimatedTickingGeoModel<GeoExampleEntity> {

	//This method should return a ResourceLocation for the animation file based on the entity state
	@Override
	public ResourceLocation getAnimationFileLocation(GeoExampleEntity entity) {
		return new ResourceLocation(GeckoLib.ModID, "animations/bat.animation.json");
	}

	//This method should return a ResourceLocation for the model file based on the entity state
	@Override
	public ResourceLocation getModelLocation(GeoExampleEntity entity) {
		return new ResourceLocation(GeckoLib.ModID, "geo/bat.geo.json");
	}

	//This method should return a ResourceLocation for the texture file based on the entity state
	@Override
	public ResourceLocation getTextureLocation(GeoExampleEntity entity) {
		return new ResourceLocation(GeckoLib.ModID, "textures/model/entity/bat.png");
	}

	//This function allows you to change model properties each frame before render
	@SuppressWarnings({ "rawtypes", "unchecked" })
	@Override
	public void setLivingAnimations(GeoExampleEntity entity, Integer uniqueID, AnimationEvent animationEvent) {
		super.setLivingAnimations(entity, uniqueID, animationEvent); //We call the super-function
		IBone head = this.getAnimationProcessor().getBone("head"); //Then we take the head bone
        	//We get the model data for an entity
		EntityModelData extraData = (EntityModelData) animationEvent.getExtraDataOfType(EntityModelData.class).get(0);
        	//And we set the head bone rotation to the interpolated pitch and yaw rotations of an entity
		head.setRotationX(extraData.headPitch * ((float) Math.PI / 180F));
		head.setRotationY(extraData.netHeadYaw * ((float) Math.PI / 180F));
	}
}
```  
### Renderer
After we created a model class, we need to create a renderer class, which tells the rendering system how to render the model. Actually, geckolib already provides all of the code on how to render the model in the GeoEntityRenderer class. What you can do is to change slightly the way it will be rendered, for example by changing the color modifier applied while rendering. Our renderer class will be located add modroot/client/renderer/entity and will be called ExampleGeoRenderer.  
```java
package software.bernie.example.client.renderer.entity; //The package our class is located in

//Imports of the classes used in this class description
import software.bernie.example.client.model.entity.ExampleEntityModel;
import software.bernie.example.entity.GeoExampleEntity;
import software.bernie.geckolib3.core.util.Color;
import software.bernie.geckolib3.renderers.geo.GeoEntityRenderer;

//The model class is derived from the GeoEntityRenderer with the template argument(<>) set to the previously made entity class
public class ExampleGeoRenderer extends GeoEntityRenderer<GeoExampleEntity> {

	//The constructor defines the model which will be used
	public ExampleGeoRenderer() {
		super(new ExampleEntityModel()); // Here we pass the previously made model into the super-constructor
	}

	//This function specifiec the color/tint of the model rendered
	//By default the model does not color red when hurt. If you want change that, you can do it like that
	public Color getRenderColor(GeoExampleEntity animatable, float partialTicks) {
		if(animatable.hurtTime>0 || animatable.deathTime > 0) { //If the hurt or death timers are greater then zero, then
            		return Color.ofRGBA(255, 153, 153, 255); //We say that the model should be colored red (you can set here any RGBA color)
       		}
        	return Color.ofRGBA(255,255,255,255); //Else we return the regular white color (and again, here can be any color you want)
    	}
}
```
## Registration
Registration is one of the most important part of writing any mod. By doing the registration we tell the Minecraft itself that we created something and that we want it to appear ingame. The registration can be performed in the main mod class in the function subscribed on the Pre-Initialisation and Initialisation events, or it can be done in the Common and Client proxies which is the best way to go, since it separates the client-only registrations from the main registration process, making the mod compatible with the server.  
In our case, we need to register the entity class and the renderer class.
### Entity
The entity should be registered both on the server and the client side on the pre-init stage, meaning that it can be registered in the main mod class or in the CommonProxy. This can be done using this line:
```java
//We register our entity class, GeoExampleEntity, we call the new entity "example", we set it's id to 0, 
//We tell that this entity belongs to the geckolib mod, and tell some information about the tracking range and velocity updates (not that important in our case)
EntityRegistry.registerModEntity(GeoExampleEntity.class, "example", 0, GeckoLibMod.instance, 160, 2, false);
```
### Renderer
The renderer is a client-only class, so it should be registered only on the client side on the init stage(after the entity is registered). This means that this class can be registered in a separated function of the main class annotated with @SideOnly(Side.CLIENT), or it can be registered int the ClientProxy. This can be done using this line:
```java
//We tell that we want to link our renderer to our entity class
RenderingRegistry.registerEntityRenderingHandler(GeoExampleEntity.class, new ExampleGeoRenderer());
```
## The result
![image](https://github.com/Goodbird-git/Geckolib-Unofficial-1.7.10/assets/80464896/41c5984f-a2b5-4107-bdb6-7364792187da)
