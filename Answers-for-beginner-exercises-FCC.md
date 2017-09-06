Basic Algorithm Scripting: Chunky Monkey

function chunkArrayInGroups(arr, size) {
  	if(size > arr.length){
		console.log("ERROR!!! Grouping amount is bigger than array length!")
		return -1;
    }
	
	let storage1 = Math.floor(arr.length / size);
	console.log("This is storage1: " + storage1);
	let storage2 = arr.length - size;
	let storage3 = arr.length - storage1 * size; // Variable Necessary for SECOND for loop to count the correct amount of indexes after FIRST for loop
	let storeArray = [];
	let backupArray = [];
	
	for (let i = storage1; i >0; i--){ // Puts in arrays into storeyArray in groups divisible by 2
		storeArray.push(arr.splice(0,size));
    
	}
	
	if(storage2 / 2 !== 1){ // if Checks to see if there are any extra index's left over after previous for loop
		for (let i = 0; i < storage3; i++){
			backupArray.push(arr[i]);
			storeArray.push(backupArray);
		}
    }
	
  	return storeArray;
}

chunkArrayInGroups(["a", "b", "c", "d"], 3);

