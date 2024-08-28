<script>
  export let banners = null;
   let selectedBanners = [];
   let body = {};

  export let eventFunction = function (bId, inserted) {};

    // export let eventFunction=function(qId,inserted){};
    // console.log("Selected questions");
    // console.log(selectedQuestions);
    // function setType(){
    //   setTimeout(()=>{window.MathJax.typeset()},1000);
    //   return "";
    // }
  
    // $:
    // {
    //   if(questions)
    //   {
    //     setType();
    //   }
    // }
  
    // function toggleSelectedQuestions(qId){
    //   let q = questions.filter(question => question._id==qId)[0];
    //   if(selectedQuestions.includes(qId))
    //   {
    //     let ind=selectedQuestions.indexOf(qId);
    //     selectedQuestions.splice(ind,1);
    //     eventFunction(q,false);
    //   }
    //   else
    //   {
    //     selectedQuestions.push(qId);
    //     eventFunction(q,true);
    //   }
    //   selectedQuestions = selectedQuestions;
    //   console.log(selectedQuestions);
    // }


  import {onMount} from 'svelte';
  import {Token} from '../../../../routes/_utils/dynamic_store.js';
  import {ApiUrl} from '../../../../routes/_utils/static_store.js';
  import { get } from 'svelte/store';

  // Array to store selected banners


  

  // Function to add or remove banner
  // function handleSelectBanner(bannerId) {
  //     const index = selectedBanners.indexOf(bannerId);
  //     if (index > -1) {
  //         // If banner is already selected, remove it
  //         selectedBanners.splice(index, 1);
  //     } else {
  //         // If banner is not selected, add it
  //         selectedBanners.push(bannerId);
  //     }
  // }


  function toggleSelectedBanners(bId) {
    let b = banners.filter((banner) => banner._id == bId)[0];
    if (selectedBanners.includes(bId)) {
      let ind = selectedBanners.indexOf(bId);
      selectedBanners.splice(ind, 1);
      eventFunction(b, false);
    } else {
      selectedBanners.push(bId);
      eventFunction(b, true);
    }
    selectedBanners = selectedBanners;
    console.log(selectedBanners);
  }

 

  // Function to submit selected banners
  async function submitSelectedBanners() {
      console.log("selectedBanners");
      console.log(selectedBanners);
      console.log("selectedBanners");
      body.banners = selectedBanners;
      var token = localStorage.getItem("token");
      var loginPath = get(ApiUrl);
      let res;
      res = await fetch(loginPath+'/panel/promotions/selectedBanners', {
          mode: 'cors',
          method: 'post',
          headers: {
              'Authorization': 'Bearer ' + token,
              'Content-Type': 'application/json'
          },
          body: JSON.stringify(body),
      });

      // Handle response...
      if(res.status==200){
			try{
					let response= await res.text();
					//console.log(response);
					response= await JSON.parse(response);
					if(response.status == "success")
					{
						alert("saved successfully");
						location.reload();
					}
					else{
						alert(response.message);
					}		
			}
			catch(e){
				// console.log("caught2");
				alert("Some problem has occured, see console for more info.");
				console.log(e);
			}
		}
		else{
					console.log(await res.text());						
				}
  }



  // async function handleDelete(bannerId){
  //     // ...existing code...
  // }

  async function handleDelete(bannerId){
          let confirmm = confirm("Really want to delete permanently?");
          if(!confirmm)
          {
              return;
          }
          var token = localStorage.getItem("token");
          var loginPath=get(ApiUrl);
          let res;
          res = await fetch(loginPath+'/panel/promotions/banner_delete/'+bannerId,{mode:'cors',method:'post',headers:{'Authorization':'Bearer '+token,'Content-Type':'application/json'}});
  
          if(res.status==200){
              try{
                      let response= await res.text();
                      response= await JSON.parse(response);
                      if(response.status == "success")
                      {
                          location.reload();
                      }
                      else{
                          console.log(response.message);
                          alert(response.message);
                      }	
              }
              catch(e){
                  console.log("caught");
                  
                  console.log(e);
              }
              
          }
          else{
                      console.log(await res.text());
                  }
      }

    // Function to scroll to top of the page
    function scrollToTop() {
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  // Function to scroll to bottom of the page
  function scrollToBottom() {
    window.scrollTo({ top: document.body.scrollHeight, behavior: 'smooth' });
  }
  
  
</script>

{#if banners && banners.length > 0}
<p class="w3-large">#Banners:{banners.length}</p>

<table class="w3-table-all w3-hoverable ">
  <thead>
    <tr class="w3-light-grey">
      <th>#</th>
      <th>Banner</th>
      <th>name</th>
      <th>Banner ID</th>
      <th>Delete</th>
      <th>Add/Remove</th> <!-- New column for Add/Remove button -->
    </tr>
  </thead>
  {#each banners as banner,index}
  <tr class="w3-hover-shadow">
    <td>{index+1}</td>
    <td class=" max-w-xs overflow-hidden">{@html atob(banner.banner)}</td>
    <td>{@html atob(banner.name)}</td>
    <td><a class="w3-text-blue" href="/promotional_banner/{banner._id}">{banner._id}</a></td>
    <td><button class="w3-text-red w3-center" on:click={()=>{handleDelete(banner._id)}} >Delete</button></td>

    <!-- Add/Remove Banner button -->
    <!-- <td>
      <button on:click={() => handleSelectBanner(banner._id)}>
        {selectedBanners.includes(banner._id) ? 'Remove Banner' : 'Add Banner'}
      </button>
    </td> -->
    {#if selectedBanners.includes(banner._id)}
            <td>
              <!-- <input class="w3-checkbox w3-input" type="checkbox" value="{question._id}" checked on:click={toggleSelectedQuestions(question._id)}/> -->
              <a
                class="w3-button w3-red"
                on:click={toggleSelectedBanners(banner._id)}
              >
                Remove</a
              >
            </td>
          {:else}
            <td>
              <a
                class="w3-button w3-blue"
                on:click={toggleSelectedBanners(banner._id)}
              >
                Add Banner</a
              >
              <!-- <input class="w3-checkbox w3-input" type="checkbox" value="{question._id}" on:click={toggleSelectedQuestions(question._id)}/> -->
            </td>
          {/if}
  </tr>
  {/each}
</table>
{/if}


<!-- <div>Selected Banners {selectedBanners.length}</div> -->


{#if selectedBanners && selectedBanners.length > 0}
  <h2 class="mt-8">Selected Banners: {selectedBanners.length}</h2>
  <table class="w3-table-all w3-hoverable">
    <thead>
      <tr class="w3-light-grey">
        <th>Name</th>
        <!-- <th>ID</th> -->
        <th>Banner</th>
      </tr>
    </thead>
    <tbody>
      {#each selectedBanners as bannerId}
        {#each banners as banner (banner._id)}
          {#if banner._id === bannerId}
            <tr class="w3-hover-shadow">
              <td>{atob(banner.name).replace(/<\/?p>/g, '')}</td>
              <!-- <td>{banner._id}</td> -->
              <!-- <td>{@html atob(banner.banner)}</td> -->
              <td class="max-w-xs overflow-auto">{@html atob(banner.banner)}</td>
            </tr>
          {/if}
        {/each}
      {/each}
    </tbody>
  </table>
{:else}
  <p>No banners selected.</p>
{/if}
<!-- <input class="w3-button w3-round w3-border" type="submit" value="All Done" > -->
<!-- Button to submit selected banners -->
<button class="w3-button w3-round w3-border mt-2" on:click={submitSelectedBanners}>Submit</button>











