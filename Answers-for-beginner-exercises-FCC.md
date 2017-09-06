Basic Algorithm Scripting: Chunky Monkey

function chunkArrayInGroups(arr, size) {
  	if(size > arr.length){
		console.log("ERROR!!! Grouping amount is bigger than array length!")
		return -1;
    }
	
	let storage1 = Math.floor(arr.length / size);
	console.log("This is storage1: " + storage1);
	let storage2 = arr.length - size;
	let storeArray = [];
	let backupArray = [];
	
	for (let i = storage1; i >0; i--){
		storeArray.push(arr.splice(0,size));
    
	}
	
	if(storage2 / 2 !== 1){
		for (let i = 0; i < storage2; i++){
			backupArray.push(arr[i]);
			storeArray.push(backupArray);
		}
    }
	
  	return storeArray;
}

chunkArrayInGroups(["a", "b", "c", "d"], 3);