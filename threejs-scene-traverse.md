```
if(scene !=null){
		scene.traverse( function ( object ) {
			//update object Physics
			if ( object.UpdatePhysics){//make sure the function is not null
				object.UpdatePhysics();
			}
			//if ( object instanceof THREE.ObjPrefabShip ) {object.update();}
		});
	}
```