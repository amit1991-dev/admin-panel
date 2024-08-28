<script>
    export let teams = null;
     let selectedTeams = [];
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
  
  
    function toggleSelectedTeams(bId) {
      let b = teams.filter((team) => team._id == bId)[0];
      if (selectedTeams.includes(bId)) {
        let ind = selectedTeams.indexOf(bId);
        selectedTeams.splice(ind, 1);
        eventFunction(b, false);
      } else {
        selectedTeams.push(bId);
        eventFunction(b, true);
      }
      selectedTeams = selectedTeams;
      console.log(selectedTeams);
    }
  
   
  
    // Function to submit selected banners
    async function submitSelectedTeams() {
        console.log("selectedTeams");
        console.log(selectedTeams);
        console.log("selectedTeams");
        body.teams = selectedTeams;
        var token = localStorage.getItem("token");
        var loginPath = get(ApiUrl);
        let res;
        res = await fetch(loginPath+'/panel/promotions/selectedTeams', {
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
  
  
  
    // async function handleDelete(teamId){
    //     // ...existing code...
    // }
  
    async function handleDelete(teamId){
            let confirmm = confirm("Really want to delete permanently?");
            if(!confirmm)
            {
                return;
            }
            var token = localStorage.getItem("token");
            var loginPath=get(ApiUrl);
            let res;
            res = await fetch(loginPath+'/panel/promotions/team_delete/'+teamId,{mode:'cors',method:'post',headers:{'Authorization':'Bearer '+token,'Content-Type':'application/json'}});
    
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
  
  {#if teams && teams.length > 0}
  <p class="w3-large">#Teams:{teams.length}</p>
  
  <table class="w3-table-all w3-hoverable ">
    <thead>
      <tr class="w3-light-grey">
        <th>#</th>
        <th>Team</th>
        <th>name</th>
        <th>Team ID</th>
        <th>Delete</th>
        <th>Add/Remove</th> <!-- New column for Add/Remove button -->
      </tr>
    </thead>
    {#each teams as team,index}
    <tr class="w3-hover-shadow">
      <td>{index+1}</td>
      <td class=" max-w-xs overflow-hidden">{@html atob(team.image)}</td>
      <td>{@html atob(team.name)}</td>
      <td><a class="w3-text-blue" href="/promotional_team/{team._id}">{team._id}</a></td>
      <td><button class="w3-text-red w3-center" on:click={()=>{handleDelete(team._id)}} >Delete</button></td>
  
      <!-- Add/Remove Banner button -->
      <!-- <td>
        <button on:click={() => handleSelectBanner(banner._id)}>
          {selectedBanners.includes(banner._id) ? 'Remove Banner' : 'Add Banner'}
        </button>
      </td> -->
      {#if selectedTeams.includes(team._id)}
              <td>
                <!-- <input class="w3-checkbox w3-input" type="checkbox" value="{question._id}" checked on:click={toggleSelectedQuestions(question._id)}/> -->
                <a
                  class="w3-button w3-red"
                  on:click={toggleSelectedTeams(team._id)}
                >
                  Remove</a
                >
              </td>
            {:else}
              <td>
                <a
                  class="w3-button w3-blue"
                  on:click={toggleSelectedTeams(team._id)}
                >
                  Add Team</a
                >
                <!-- <input class="w3-checkbox w3-input" type="checkbox" value="{question._id}" on:click={toggleSelectedQuestions(question._id)}/> -->
              </td>
            {/if}
    </tr>
    {/each}
  </table>
  {/if}
  
  
  <!-- <div>Selected Banners {selectedBanners.length}</div> -->
  
  
  {#if selectedTeams && selectedTeams.length > 0}
    <h2 class="mt-8">Selected Teams: {selectedTeams.length}</h2>
    <table class="w3-table-all w3-hoverable">
      <thead>
        <tr class="w3-light-grey">
          <th>Name</th>
          <!-- <th>ID</th> -->
          <th>Team</th>
        </tr>
      </thead>
      <tbody>
        {#each selectedTeams as teamId}
          {#each teams as team (team._id)}
            {#if team._id === teamId}
              <tr class="w3-hover-shadow">
                <td>{atob(team.name).replace(/<\/?p>/g, '')}</td>
                <!-- <td>{banner._id}</td> -->
                <!-- <td>{@html atob(banner.banner)}</td> -->
                <td class="max-w-xs overflow-auto">{@html atob(team.image)}</td>
              </tr>
            {/if}
          {/each}
        {/each}
      </tbody>
    </table>
  {:else}
    <p>No teams selected.</p>
  {/if}
  <!-- <input class="w3-button w3-round w3-border" type="submit" value="All Done" > -->
  <!-- Button to submit selected banners -->
  <button class="w3-button w3-round w3-border mt-2" on:click={submitSelectedTeams}>Submit</button>
  
  
  
  
  
  
  
  
  
  
  
  