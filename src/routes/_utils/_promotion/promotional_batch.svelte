<script>
	import { onMount } from "svelte";
	import { Token } from "../dynamic_store.js";
	import { ApiUrl } from "../static_store.js";
	import { get } from "svelte/store";
	import ImageUpload from "../imageUpload.svelte";

	import cloneDeep from "lodash.clonedeep";
	// import _ from 'lodash';

	import { bind, prevent_default } from "svelte/internal";
    import { Stream } from "form-data";

	// export var question;
	var loginPath = get(ApiUrl);
	// var chapters = null;
	// var topics = null;
	// var subtopics = null;
	// var subjects = [];
	// var streams = [];
	// var chapters =[];
	// var topics =[];
	// var exams = [];
	// export var bodyJson;
	export var body = {};
	export var edit = false;
	// let edit = false;

	function initializeTinyMice() {
		tinymce.init({
			selector: "textarea", // change this value according to your HTML
			plugins: "advlist link image lists table",
			table_appearcance_options: false,
			content_css:
				"/home/vikas/gits/gravity_admission/src/routes/_utils/content.css",
		});
	}
	// "/home/hexagon/Documents/gravity_admission/src/routes/_utils/content.css"
	onMount(async () => {
		setTimeout(() => {
			initializeTinyMice();
		}, 2000);
		//  console.log(bodyJson);
		//  console.log(body);
		console.log(edit);
		var token = localStorage.getItem("token");
		if (!token) {
			console.log("yes");
			location.href = "/login";
		}
		Token.set(token);

		if (edit) {
			console.log("editing mode for a question");
			console.log(body.image);

			body.image = atob(body.image);
			body.name = atob(body.name);
			body.description = atob(body.description);

			return;
		}

	});




	async function saveBatch() {
		console.log(body);
		let data = cloneDeep(body);
		console.log('tinymce.get("image").getContent()');
		console.log(tinymce.get("image").getContent());
		console.log('tinymce.get("image").getContent()');
		data.image = btoa(tinymce.get("image").getContent());
		console.log("data.image");
		console.log(data.image);
		console.log("data.image");
		data.name = btoa(tinymce.get("name").getContent());
		data.description = btoa(tinymce.get("description").getContent());
		data.class = btoa(tinymce.get("class").getContent());
		data.stream = btoa(tinymce.get("stream").getContent());
		data.centre = btoa(tinymce.get("centre").getContent());
		data.total_test = btoa(tinymce.get("total_test").getContent());
		data.total_lecture = btoa(tinymce.get("total_lecture").getContent());
		data.total_module = btoa(tinymce.get("total_module").getContent());
		
		console.log("This is start data");
		console.log(data);
		console.log("This is start data");

		//checks for the question value!
		var keys = Object.keys(data);

		for (var key of keys) {
			if (data[key] == "-") {
				console.log("deleting: " + key);
				delete data[key];
			}
		}

		//checks end
		console.log("This is end data");
		console.log(data);
		console.log("This is end data");

		let token = localStorage.getItem("token");
		var res;
		if (edit) {
			res = await fetch(loginPath + "/panel/promotions/batch_edit/", {
				mode: "cors",
				method: "post",
				headers: {
					Authorization: "Bearer " + token,
					"Content-Type": "application/json",
				},
				body: JSON.stringify(data),
			});
		} else {
			res = await fetch(loginPath + "/panel/promotions/batch_create/", {
				mode: "cors",
				method: "post",
				headers: {
					Authorization: "Bearer " + token,
					"Content-Type": "application/json",
				},
				body: JSON.stringify(data),
			});
		}

		if (res.status == 200) {
			try {
				let response = await res.text();
				//console.log(response);
				response = await JSON.parse(response);
				if (response.status == "success") {
					alert("saved successfully");
					location.reload();
					// location.href="/questions";
				} else {
					// console.log(response.message);
					alert(response.message);
				}
			} catch (e) {
				console.log("caught");
				alert("Some problem has occured, see console for more info.");
				console.log(e);
			} finally {
			}
		} else {
			console.log(await res.text());
		}
	}


	async function handleDelete() {
		let confirmm = confirm("Really want to delete permanently?");
		if (!confirmm) {
			return;
		}
		var token = localStorage.getItem("token");
		var loginPath = get(ApiUrl);
		let res;
		res = await fetch(loginPath + "/panel/promotions/batch_delete/" + body._id, {
			mode: "cors",
			method: "post",
			headers: {
				Authorization: "Bearer " + token,
				"Content-Type": "application/json",
			},
		});

		if (res.status == 200) {
			try {
				let response = await res.text();
				response = await JSON.parse(response);
				if (response.status == "success") {
					location.href = "/promotional_batch";
				} else {
					console.log(response.message);
					alert(response.message);
				}
			} catch (e) {
				console.log("caught");

				console.log(e);
			}
		} else {
			console.log(await res.text());
		}
	}

	

	

    

	
</script>

<!-- <button class="btn" on:click={showdata} >Show data</button>
<p>{showdata_data}</p> -->

<h3 class="w3-black w3-round w3-padding width">
	{edit ? "Edit a" : "Create a"}
	<span class="w3-text-grey"> Batch</span>
</h3>
<!-- <div class="w-full float-left">
	<div
		class="shadow-2xl border-[1px] p-2 rounded-md mx-1 my-2 w-48 bg-gray-200 border-gray-300"
	>
		<span>For Advanced?</span>
		<input
			type="radio"
			checked={body.for_advanced}
			on:click={toggleAdvanced}
		/>
	</div>
</div> -->
<div class="width">
	{#if edit}
		<button
			class="w3-red w3-text-white w3-padding w3-margin w3-center"
			on:click={handleDelete}>Delete?</button
		>
	{/if}
	<form id="registration" class="">
		

		<section class=" shadow-2xl border-[1px] p-3 rounded-sm mt-10">
			<h4>Batch</h4>

			<br />
			<label for="image">Batch Image*</label>
			<textarea
				id="image"
				class="w3-input w3-round w3-border"
				placeholder="image"
				bind:value={body.image}
			/>
		</section>	

		<hr />

		<section class=" shadow-2xl border-[1px] p-3 rounded-sm mt-10">
				<!-- <h4>Batch Name</h4> -->
				<br />
				
				<label for="name">Batch Name*</label>

					<textarea
						id="name"
						class="w3-input w3-margin w3-round w3-border"
						placeholder=" Batch Name"
						bind:value={body.name}
					/>

					<hr />
		</section>
		<hr />
		<section class=" shadow-2xl border-[1px] p-3 rounded-sm mt-10">
			<!-- <h4>Batch Description</h4> -->
			<br />
			
			<label for="description">Batch Description*</label>

				<textarea
					id="description"
					class="w3-input w3-margin w3-round w3-border"
					placeholder=" Description"
					bind:value={body.description}
				/>

				<hr />
	</section>
	<hr />

	<section class=" shadow-2xl border-[1px] p-3 rounded-sm mt-10">
		<!-- <h4>Class</h4> -->

		<br />
		<label for="image">Class*</label>
		<textarea
			id="class"
			class="w3-input w3-round w3-border"
			placeholder="Class"
			bind:value={body.class}
		/>
	</section>	

	<hr />

	<section class=" shadow-2xl border-[1px] p-3 rounded-sm mt-10">
			<!-- <h4>Stream</h4> -->
			<br />
			
			<label for="stream">Stream*</label>
			<textarea
					id="stream"
					class="w3-input w3-margin w3-round w3-border"
					placeholder=" Stream"
					bind:value={body.stream}
				/>

				<hr />
	</section>
	<hr />
	<section class=" shadow-2xl border-[1px] p-3 rounded-sm mt-10">
		<!-- <h4>Center</h4> -->
		<br />
		
		<label for="centre">Center*</label>
        	<textarea
				id="centre"
				class="w3-input w3-margin w3-round w3-border"
				placeholder=" Center"
				bind:value={body.centre}
			/>

			<hr />
    </section>
        <hr />
		
		<section class=" shadow-2xl border-[1px] p-3 rounded-sm mt-10">
			<!-- <h4>Number of Test</h4> -->
	
			<br />
			<label for="image">Number of Test</label>
			<textarea
				id="total_test"
				class="w3-input w3-round w3-border"
				placeholder="Number of Test"
				bind:value={body.total_test}
			/>
		</section>	
	
		<hr />
	
		
		<section class=" shadow-2xl border-[1px] p-3 rounded-sm mt-10">
			<!-- <h4>Number of Module</h4> -->
			<br />
			
				<p>Number of Module</p>
	
				<textarea
					id="total_module"
					class="w3-input w3-margin w3-round w3-border"
					placeholder=" Number of Module"
					bind:value={body.total_module}
				/>
	
				<hr />
		</section>
			<hr />

			<section class=" shadow-2xl border-[1px] p-3 rounded-sm mt-10">
				<!-- <h4>Number of Lecture</h4> -->
				<br />
				
					<p>Number of Lecture</p>
	
					<textarea
						id="total_lecture"
						class="w3-input w3-margin w3-round w3-border"
						placeholder=" Number of Lecture"
						bind:value={body.total_lecture}
					/>
	
					<hr />
		    </section>
		    <hr />
		
		<div class="md:flex md:items-center mt-4 mb-5 float-right">
			<div class="md:w-1/3 flex">
			  <button
				class="shadow bg-blue-800 hover:bg-blue-700 focus:shadow-outline focus:outline-none text-white font-bold py-2 px-4 rounded object-right"
				on:click={saveBatch}
				type="submit"
			  >
				Done
			  </button>
			</div>
			<div class="md:w-2/3" />
		  </div>
	</form>
</div>

<style>
	h1,
	figure,
	p {
		text-align: center;
		margin: 0;
	}

	h1 {
		/* font-size: 2.8em; */
		text-transform: uppercase;
		font-weight: 700;
		margin: 5px;
		/* font-family: 'MonteCarlo', cursive; */
	}

	figure {
		margin: 0 0 1em 0;
	}

	img {
		width: 100%;
		max-width: 400px;
		margin: 0 0 1em 0;
	}

	@media (min-width: 480px) {
		h1 {
			font-size: 4em;
		}
	}

	.item {
		padding: 10px;
		display: block;
		width: 100%;
		text-decoration: none;
		margin: 1px;
		background-color: rgb(255, 255, 255);
	}
	.item:hover {
		/* background-color: rgb(191, 201, 255); */
		cursor: pointer;
	}
	p {
		text-align: left;
		/* font-family: 'Merriweather', serif; */
	}

	a {
		text-decoration: none;
	}
	textarea {
		width: 80%;
	}
	select {
		width: 100%;
	}

	.width {
		width: 100%;
		/* background: red; */
	}
	.label {
		font-size: 50%;
		color: grey;
	}

	input[type="radio"] {
		display: inline;
		width: 50px;
	}

	h2,
	h3,
	h4 {
		font-size: 250%;
	}

	.ztop {
		z-index: 10;
	}
</style>
