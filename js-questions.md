- 从arr中随机拿出元素，尽可能平均地放入group中
<pre>
var arr = [1,2,3,4,5,6,7,8,9],
	group = [[],[],[],[]];
function average_arr(arr,group) {
	var random_arr = [],
		counter = arr.length / group.length;
	for (var i = arr.length; i > 0; i--) {
		var random_index = parseInt(Math.random()*i);

		random_arr.push(arr[random_index]);
		arr.splice(random_index,1);
	}
	for (let i = 0; i < counter; i++) {
		for (let j = 0; j < group.length; j++) {
			if (typeof random_arr[j + i * group.length] !== 'undefined') {
				group[j].push(random_arr[j + i * group.length]);
			}
		}
	}
	return group;
}
average_arr(arr,group);
</pre>