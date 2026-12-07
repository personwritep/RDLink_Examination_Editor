// ==UserScript==
// @name        RDLink Examination Editor 🔵
// @namespace        http://tampermonkey.net/
// @version        0.1
// @description        ブログ編集画面でインストール用・リダイレクト用のリンクカードからリポジトリを開く「Shift+左Click」
// @author        GitHub User & Ameba Blog User
// @match        https://blog.ameba.jp/ucs/entry/srventryinsertinput.do*
// @match        https://blog.ameba.jp/ucs/entry/srventryupdateinput.do*
// @icon        https://www.google.com/s2/favicons?sz=64&domain=ameba.jp
// @noframes
// @grant        none
// @updateURL        https://github.com/personwritep/RDLink_Examination_Editor/raw/main/RDLink_Examination_Editor.user.js
// @downloadURL        https://github.com/personwritep/RDLink_Examination_Editor/raw/main/RDLink_Examination_Editor.user.js
// ==/UserScript==


let listen=Symbol();


if(document.querySelector('.cke_wysiwyg_frame') !=null){ //「通常表示」から実行開始
    let editor_iframe=document.querySelector('.cke_wysiwyg_frame');
    if(editor_iframe){
        let iframe_doc=editor_iframe.contentWindow.document;
        if(iframe_doc){

            if(!iframe_doc[listen]){
                iframe_doc.addEventListener('click', check_link);
                iframe_doc[listen]=true; }}


        function check_link(event){
            let targetElement=
                event.target instanceof Element ? event.target : event.target.parentElement;
            let link_card=targetElement?.closest('.ogpCard_link');
            if(link_card && event.shiftKey){
                let link_url=link_card.getAttribute('href');
                let parts= link_url.split('/');

                if(link_url.includes('/raw/main/')){ // インストールリンクの場合
                    let to_url=parts.slice(0, 5).join('/');
                    window.open(to_url, '_blank'); }

                else if(link_url.includes('github.io')){ // リダイレクトリンクの場合
                    let owner=parts.slice(2, 4).join('/');
                    owner=owner.replace('.github.io', '');
                    let to_url='https://github.com/'+ owner;
                    window.open(to_url, '_blank'); }

            }} // check_link()

        } // if(editor_iframe)

} // if(document.querySelector('.cke_wysiwyg_frame') !=null)
