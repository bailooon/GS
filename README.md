//Matheus Flávio Carvalho Bailon - 98656
// Kaique Almeida Aleixo Pereira - 98627

import 'dart:convert';

import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;
import 'package:shared_preferences/shared_preferences.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Flutter Demo',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
      ),
      home: IdEntryScreen()
    );
  }
}

// Model //

class Atividade {
  final String id;
  final String nome;
  final String descricao;
  final String duracaoMin;
  final String categoria;
  final String criador;

  Atividade({
    required this.id,
    required this.nome,
    required this.descricao,
    required this.duracaoMin,
    required this.categoria,
    required this.criador,
  });

  factory Atividade.fromJson(Map<String, dynamic> json) {
    // cobre tanto `id` quanto `_id`
    return Atividade(
      id: json['id']?.toString() ?? json['_id']?.toString() ?? '',
      nome: json['nome']?.toString() ?? '',
      descricao: json['descricao']?.toString() ?? '',
      duracaoMin: json['duracaoMin']?.toString() ?? '',
      categoria: json['categoria']?.toString() ?? '',
      criador: json['criador']?.toString() ?? '',
    );
  }

  Map<String, dynamic> toJson() {
    return {'nome': nome, 'descricao': descricao, 'duracaoMin': duracaoMin, 'categoria': categoria, 'criador': criador};
  }
}

// IdEntryScreen

class IdEntryScreen extends StatefulWidget {
  const IdEntryScreen({super.key});

  @override
  State<IdEntryScreen> createState() => _IdEntryScreenState();
}

class _IdEntryScreenState extends State<IdEntryScreen> {
  final TextEditingController _idController = TextEditingController();
  bool _loading = true;

  @override
  void initState() {
    super.initState();
    _loadSavedId();
  }

  Future<void> _loadSavedId() async {
    setState(() => _loading = true);
    final sp = await SharedPreferences.getInstance();
    final saved = sp.getString('id') ?? '';
    _idController.text = saved;
    setState(() => _loading = false);
  }

  Future<void> _saveAndContinue() async {
    final id = _idController.text.trim();
    if (id.isEmpty) {
      ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Por favor, informe o id')));
      return;
    }
    final sp = await SharedPreferences.getInstance();
    await sp.setString('id', id);

    // navegar para a lista, passando o id como parâmetro
    Navigator.of(context).pushReplacement(
      MaterialPageRoute(builder: (_) => AtividadeListScreen(id: id)),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Informe seu Id'), centerTitle: true),
      body: _loading
          ? const Center(child: CircularProgressIndicator())
          : Padding(
              padding: const EdgeInsets.all(16),
              child: Column(
                children: [
                  TextField(
                    controller: _idController,
                    keyboardType: TextInputType.text,
                    decoration: const InputDecoration(
                      labelText: 'Id',
                      border: OutlineInputBorder(),
                      hintText: 'Ex: 10001',
                    ),
                  ),
                  const SizedBox(height: 16),
                  ElevatedButton.icon(
                    onPressed: _saveAndContinue,
                    icon: const Icon(Icons.arrow_forward),
                    label: const Text('Continuar'),
                  ),
                ],
              ),
            ),
    );
  }
}


// AtividadeListScreen

class AtividadeListScreen extends StatefulWidget {
  final String id;
  const AtividadeListScreen({super.key, required this.id});

  @override
  State<AtividadeListScreen> createState() => _AtividadeListScreenState();
}

class _AtividadeListScreenState extends State<AtividadeListScreen> {
  static const String baseUrl =
      'https://vida-equilibrio-api-69a356625afd.herokuapp.com';
  List<Atividade> atividades = [];
  bool isLoading = false;

  @override
  void initState() {
    super.initState();
    fetchAtividades();
  }

  Future<void> fetchAtividades() async {
    setState(() => isLoading = true);
    try {
      final url = Uri.parse('$baseUrl/atividades/?criador=${widget.id}');
      final res = await http.get(url);
      if (res.statusCode == 200) {
        final body = jsonDecode(res.body);
        if (body is List) {
          atividades = body.map((e) => Atividade.fromJson(e)).toList();
        } else {
          atividades = [];
        }
      } else {
        atividades = [];
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Erro ao buscar: ${res.statusCode}')),
        );
      }
    } catch (e) {
      atividades = [];
      ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('Erro de rede: $e')));
    } finally {
      setState(() => isLoading = false);
    }
  }

  Future<void> deleteAtividade(String id) async {
    setState(() => isLoading = true);
    try {
      final url = Uri.parse('$baseUrl/atividades/$id');
      final res = await http.delete(url);
      if (res.statusCode == 200) {
        ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Excluído com sucesso')));
        await fetchAtividades();
      } else {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Erro ao excluir: ${res.statusCode}')),
        );
      }
    } catch (e) {
      ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('Erro de rede: $e')));
    } finally {
      setState(() => isLoading = false);
    }
  }

  void openAddForm() async {
    final result = await Navigator.of(context).push<bool>(
      MaterialPageRoute(builder: (_) => AtividadeFormScreen(id: widget.id)),
    );

    // se salvou (retornou true), recarrega a lista
    if (result == true) {
      fetchAtividades();
    }
  }

  Future<void> _changeId() async {
    // permite mudar ID: limpa o saved ID e volta para a tela de entrada
    final sp = await SharedPreferences.getInstance();
    await sp.remove('id');
    Navigator.of(context).pushReplacement(MaterialPageRoute(builder: (_) => const IdEntryScreen()));
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Atividades - Id: ${widget.id}'),
        actions: [
          IconButton(
            tooltip: 'Mudar ID',
            onPressed: _changeId,
            icon: const Icon(Icons.switch_account),
          ),
          IconButton(
            tooltip: 'Atualizar',
            onPressed: fetchAtividades,
            icon: const Icon(Icons.refresh),
          ),
        ],
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: openAddForm,
        child: const Icon(Icons.add),
      ),
      body: isLoading
          ? const Center(child: CircularProgressIndicator())
          : atividades.isEmpty
              ? const Center(child: Text('Nenhuma atividade cadastrada para este Id'))
              : RefreshIndicator(
                  onRefresh: fetchAtividades,
                  child: ListView.builder(
                    padding: const EdgeInsets.all(8),
                    itemCount: atividades.length,
                    itemBuilder: (context, i) {
                      final p = atividades[i];
                      return Card(
                        elevation: 2,
                        margin: const EdgeInsets.symmetric(vertical: 6),
                        child: ListTile(
                          leading: SizedBox(
                            width: 64,
                            height: 64,
                          ),
                          title: Text(p.nome, style: const TextStyle(fontWeight: FontWeight.bold)),
                          subtitle: Text('descricao: ${p.descricao} || Duração em Min: ${p.duracaoMin} || Categoria: ${p.categoria}'),
                          trailing: IconButton(
                            icon: const Icon(Icons.delete, color: Colors.red),
                            onPressed: () async {
                              final confirm = await showDialog<bool>(
                                context: context,
                                builder: (_) => AlertDialog(
                                  title: const Text('Confirmar exclusão'),
                                  content: Text('Excluir "${p.nome}" ?'),
                                  actions: [
                                    TextButton(onPressed: () => Navigator.pop(context, false), child: const Text('Cancelar')),
                                    ElevatedButton(onPressed: () => Navigator.pop(context, true), child: const Text('Excluir')),
                                  ],
                                ),
                              );
                              if (confirm == true) {
                                await deleteAtividade(p.id);
                              }
                            },
                          ),
                        ),
                      );
                    },
                  ),
                ),
    );
  }
}

// Atividade Form Screen

class AtividadeFormScreen extends StatefulWidget {
  final String id;
  const AtividadeFormScreen({super.key, required this.id});

  @override
  State<AtividadeFormScreen> createState() => _AtividadeFormScreenState();
}

class _AtividadeFormScreenState extends State<AtividadeFormScreen> {
  static const String baseUrl = 'https://vida-equilibrio-api-69a356625afd.herokuapp.com';
  final _formKey = GlobalKey<FormState>();
  final TextEditingController _nomeController = TextEditingController();
  final TextEditingController _descricaoController = TextEditingController();
  final TextEditingController _duracaoMinController = TextEditingController();
  final TextEditingController _categoriaController = TextEditingController();
  final TextEditingController _criadorController = TextEditingController();
  bool _saving = false;
  String _imagePreviewUrl = '';

  @override
  void initState() {
    super.initState();
  }

  Future<void> _saveAtividade() async {
    if (!_formKey.currentState!.validate()) return;

    final atividade = Atividade(
      id: '',
      criador: widget.id,
      descricao: _descricaoController.text.trim(),
      nome: _nomeController.text.trim(),
      categoria: _categoriaController.text.trim(),
      duracaoMin: _duracaoMinController.text.trim(),
    );

    setState(() => _saving = true);
    try {
      final url = Uri.parse('$baseUrl/atividades');
      final res = await http.post(
        url,
        headers: {'Content-Type': 'application/json'},
        body: jsonEncode(atividade.toJson()),
      );

      if (res.statusCode == 200 || res.statusCode == 201) {
        ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Atividade salva com sucesso')));
        Navigator.of(context).pop(true); // retorna true indicando que salvou
      } else {
        ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('Erro ao salvar: ${res.statusCode}')));
      }
    } catch (e) {
      ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text('Erro de rede: $e')));
    } finally {
      setState(() => _saving = false);
    }
  }

  @override
  void dispose() {
    _descricaoController.dispose;
    _duracaoMinController.dispose();
    _nomeController.dispose();
    _categoriaController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Nova Atividade')),
      body: SingleChildScrollView(
        padding: const EdgeInsets.all(16),
        child: Column(
          children: [
            // Mostrar ID no topo (carregado do shared prefs e passado via parâmetro)
            Row(
              children: [
                const Icon(Icons.badge, size: 20),
                const SizedBox(width: 8),
                Text('Id: ${widget.id}', style: const TextStyle(fontWeight: FontWeight.bold)),
              ],
            ),
            const SizedBox(height: 12),
            Form(
              key: _formKey,
              child: Column(
                children: [
                  TextFormField(
                    controller: _nomeController,
                    decoration: const InputDecoration(labelText: 'Nome', border: OutlineInputBorder()),
                    validator: (v) => (v == null || v.trim().isEmpty) ? 'Nome é obrigatório' : null,
                  ),
                  const SizedBox(height: 12),
                  TextFormField(
                    controller: _descricaoController,
                    decoration: const InputDecoration(labelText: 'descrição', border: OutlineInputBorder()),
                    keyboardType: TextInputType.number,
                    validator: (v) => (v == null || v.trim().isEmpty) ? 'descrição é obrigatório' : null,
                  ),
                  const SizedBox(height: 20),
                  TextFormField(
                    controller: _duracaoMinController,
                    decoration: const InputDecoration(labelText: 'duração Min', border: OutlineInputBorder(), hintText: 'Ex: 50'),
                    keyboardType: TextInputType.number,
                    validator: (v) => (v == null || v.trim().isEmpty) ? 'duração Min é obrigatório' : null,
                  ),
                  const SizedBox(height: 20),
                  TextFormField(
                    controller: _categoriaController,
                    decoration: const InputDecoration(labelText: 'categoria', border: OutlineInputBorder()),
                    keyboardType: TextInputType.number,
                    validator: (v) => (v == null || v.trim().isEmpty) ? 'categoria é obrigatório' : null,
                  ),
                  const SizedBox(height: 20),
                  SizedBox(
                    width: double.infinity,
                    child: ElevatedButton.icon(
                      icon: _saving ? const SizedBox(width: 16, height: 16, child: CircularProgressIndicator(strokeWidth: 2)) : const Icon(Icons.save),
                      label: Text(_saving ? 'Salvando...' : 'Salvar'),
                      onPressed: _saving ? null : _saveAtividade,
                    ),
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}

