<script>
    export let programs = null;
     let selectedPrograms = [];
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
  
  
    function toggleSelectedPrograms(bId) {
      let b = programs.filter((program) => program._id == bId)[0];
      if (selectedPrograms.includes(bId)) {
        let ind = selectedPrograms.indexOf(bId);
        selectedPrograms.splice(ind, 1);
        eventFunction(b, false);
      } else {
        selectedPrograms.push(bId);
        eventFunction(b, true);
      }
      selectedPrograms = selectedPrograms;
      console.log(selectedPrograms);
    }
  
   
  
    // Function to submit selected banners
    async function submitSelectedPrograms() {
        console.log("selectedPrograms");
        console.log(selectedPrograms);
        console.log("selectedPrograms");
        body.programs = selectedPrograms;
        var token = localStorage.getItem("token");
        var loginPath = get(ApiUrl);
        let res;
        res = await fetch(loginPath+'/panel/promotions/selectedPrograms', {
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
  
  
  
    // async function handleDelete(programId){
    //     // ...existing code...
    // }
  
    async function handleDelete(programId){
            let confirmm = confirm("Really want to delete permanently?");
            if(!confirmm)
            {
                return;
            }
            var token = localStorage.getItem("token");
            var loginPath=get(ApiUrl);
            let res;
            res = await fetch(loginPath+'/panel/promotions/program_delete/'+programId,{mode:'cors',method:'post',headers:{'Authorization':'Bearer '+token,'Content-Type':'application/json'}});
    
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
  
  {#if programs && programs.length > 0}
  <p class="w3-large">#Programs:{programs.length}</p>
  
  <table class="w3-table-all w3-hoverable ">
    <thead>
      <tr class="w3-light-grey">
        <th>#</th>
        <th>Program</th>
        <th>name</th>
        <th>Program ID</th>
        <th>Delete</th>
        <th>Add/Remove</th> <!-- New column for Add/Remove button -->
      </tr>
    </thead>
    {#each programs as program,index}
    <tr class="w3-hover-shadow">
      <td>{index+1}</td>
      <td class=" max-w-xs overflow-hidden">{@html atob(program.image)}</td>
      <td>{@html atob(program.name)}</td>
      <td><a class="w3-text-blue" href="/promotional_program/{program._id}">{program._id}</a></td>
      <td><button class="w3-text-red w3-center" on:click={()=>{handleDelete(program._id)}} >Delete</button></td>
  
      <!-- Add/Remove Banner button -->
      <!-- <td>
        <button on:click={() => handleSelectBanner(banner._id)}>
          {selectedBanners.includes(banner._id) ? 'Remove Banner' : 'Add Banner'}
        </button>
      </td> -->
      {#if selectedPrograms.includes(program._id)}
              <td>
                <!-- <input class="w3-checkbox w3-input" type="checkbox" value="{question._id}" checked on:click={toggleSelectedQuestions(question._id)}/> -->
                <a
                  class="w3-button w3-red"
                  on:click={toggleSelectedPrograms(program._id)}
                >
                  Remove</a
                >
              </td>
            {:else}
              <td>
                <a
                  class="w3-button w3-blue"
                  on:click={toggleSelectedPrograms(program._id)}
                >
                  Add Program</a
                >
                <!-- <input class="w3-checkbox w3-input" type="checkbox" value="{question._id}" on:click={toggleSelectedQuestions(question._id)}/> -->
              </td>
            {/if}
    </tr>
    {/each}
  </table>
  {/if}
  
  
  <!-- <div>Selected Banners {selectedBanners.length}</div> -->
  
  
  {#if selectedPrograms && selectedPrograms.length > 0}
    <h2 class="mt-8">Selected Programs: {selectedPrograms.length}</h2>
    <table class="w3-table-all w3-hoverable">
      <thead>
        <tr class="w3-light-grey">
          <th>Name</th>
          <!-- <th>ID</th> -->
          <th>Program</th>
        </tr>
      </thead>
      <tbody>
        {#each selectedPrograms as programId}
          {#each programs as program (program._id)}
            {#if program._id === programId}
              <tr class="w3-hover-shadow">
                <td>{atob(program.name).replace(/<\/?p>/g, '')}</td>
                <!-- <td>{banner._id}</td> -->
                <!-- <td>{@html atob(banner.banner)}</td> -->
                <td class="max-w-xs overflow-auto">{@html atob(program.image)}</td>
              </tr>
            {/if}
          {/each}
        {/each}
      </tbody>
    </table>
  {:else}
    <p>No programs selected.</p>
  {/if}
  <!-- <input class="w3-button w3-round w3-border" type="submit" value="All Done" > -->
  <!-- Button to submit selected banners -->
  <button class="w3-button w3-round w3-border mt-2" on:click={submitSelectedPrograms}>Submit</button>
  
  
  
  
  
  
  
  
  
  
  
  